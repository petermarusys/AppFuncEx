# AppFunction Testing Agent ↔ Gemini & Local Server UML Sequence Diagrams (Google TV)

Captured from live `adb logcat` during UI testing of `com.peyo.agent` on Google TV device `24A0011590000084` (restarted via [`./startAppFunctionTestingAgent`](startAppFunctionTestingAgent) with [`ShellIdentityInstrumentation.kt`](src/com/peyo/agent/ShellIdentityInstrumentation.kt)):
- **Cloud Gemini Run (`GeminiProvider`, PID `6118`)**: `gemini-4-hydrogen` (`service_tier=standard`), prompt `"set sleep timer 5 minutes"` (`09:36:26.005` – `09:36:47.788`, `21.78s`).
- **Local Server Run (`LocalProvider`, PID `6488`)**: `gemma4:e4b` on local Ollama server `http://192.168.102.61:11434` (`num_ctx=32768`), prompt `"set sleep timer 5 minutes"` (`09:46:45.628` – `09:46:59.736`, `14.11s` including `5.56s` cold model load).

---

## 1. End-to-End Component Architecture Sequence Diagram (`App Components` ↔ `Gemini API` & `AppFunctionService`)

This diagram models the component-level interaction across [`AgentDemoViewModel.kt`](src/com/peyo/agent/ui/screens/agentdemo/AgentDemoViewModel.kt), [`AgentOrchestrator.kt`](src/com/peyo/agent/domain/AgentOrchestrator.kt), [`ExecuteAppFunctionUseCase.kt`](src/com/peyo/agent/domain/appfunction/ExecuteAppFunctionUseCase.kt), [`AgentInternalTools.kt`](src/com/peyo/agent/data/AgentInternalTools.kt) / [`ToolDiscoveryTools.kt`](src/com/peyo/agent/data/ToolDiscoveryTools.kt), [`GeminiProviderImpl.kt`](src/com/peyo/agent/data/GeminiProviderImpl.kt), and the external target `AppFunctionService` (`com.google.android.apps.tv.launcherx`).

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as AgentDemoScreen / ViewModel
    participant DB as RoomChatRepository
    participant Orch as AgentOrchestrator
    participant Exec as ExecuteAppFunctionUseCase
    participant Disc as AgentInternalTools / ToolDiscoveryTools
    participant AFM as Android AppFunctionManager
    participant Target as Google TV LauncherX (AppFunctionService)
    participant GP as GeminiProviderImpl (Tag: GeminiProvider)
    participant Gemini as Gemini Interactions API (v1beta)

    rect rgb(240, 246, 255)
        Note over UI,Gemini: 1. App Startup — Shell Identity & Model Discovery
        Note over UI,AFM: ShellIdentityInstrumentation adopts android.permission.EXECUTE_APP_FUNCTIONS
        UI->>GP: getAvailableModels()
        GP->>Gemini: GET /v1beta/models?pageSize=100 (x-goog-api-key)
        Gemini-->>GP: 200 OK { models: [...] }
        GP-->>UI: Filter ALLOWED_MODELS + supports "generateContent"
    end

    rect rgb(245, 252, 245)
        Note over User,Gemini: 2. Multi-Turn Progressive Tool Discovery & AppFunction Execution
        User->>UI: Submit prompt ("set sleep timer 5 minutes")
        UI->>DB: Insert PENDING user MessageEntity
        DB-->>Orch: observePendingMessagesUseCase emits MessageEntity
        Orch->>Orch: _status = Thinking -> GetAppFunctionsUseCase(progressiveToolDisclosure=true)
        Orch->>Disc: buildTools(installedAppFunctions)
        Disc-->>Orch: activeTools = [getCurrentLocation, geocodeAddress, generateImage, expand_tool_description, expand_function_declarations]
        Orch->>Orch: _status = CheckingCapabilities

        loop While HandleResult == Continue
            Orch->>GP: generateResponse(previousInteractionId, llmInput, activeTools, modelName, serviceTier)
            Note right of GP: Log.d("GeminiProvider", "Gemini Request <len> <redactedJson>")
            GP->>Gemini: POST /v1beta/interactions (x-goog-api-key, Api-Revision: 2026-05-20)
            Gemini-->>GP: 200 OK { id, status, service_tier, usage, steps: [thought, function_call | model_output] }
            Note right of GP: Log.d("GeminiProvider", "Gemini Response <len> <json>")
            GP-->>Orch: LlmResponse.Success(interactionId, parts)
            Orch->>DB: UpdateThread(interactionId) & UpdateMessage(PROCESSED)

            alt Response contains function_call step(s) (status = "requires_action")
                Orch->>Orch: ConvertInputToAppFunctionDataUseCase(arguments)
                Orch->>Exec: invoke(matchingTool, appFunctionData, threadId)

                alt Internal Discovery Tool (packageName == "android")
                    Exec->>Disc: executeInternalTool(expand_tool_description | expand_function_declarations)
                    alt L1: expand_tool_description
                        Disc-->>Exec: ExecuteAppFunctionResult.Data(instructions + function_ids)
                        Exec-->>Orch: Data -> _status = ExploringApps([packageName])
                    else L2: expand_function_declarations
                        Disc-->>Exec: ExecuteAppFunctionResult.ToolsDiscovered(loadedJson, AppFunctionMetadata[])
                        Exec-->>Orch: ToolsDiscovered -> append schemas to activeTools & _status = PlanningWithFunctions
                    end
                else External AppFunction (e.g. com.google.android.apps.tv.launcherx)
                    Orch->>Orch: _status = InvokingTool(functionId, packageName)
                    Exec->>AFM: executeAppFunction(ExecuteAppFunctionRequest)
                    AFM->>Target: Bind & invoke AppFunctionService
                    Target-->>AFM: ExecuteAppFunctionResponse.Success(AppFunctionData)
                    AFM-->>Exec: Return AppFunctionData
                    Exec->>Exec: ConvertAppFunctionDataToJsonUseCase(returnValue)
                    Exec-->>Orch: ExecuteAppFunctionResult.Data(formattedJson)
                end

                Note over Orch: HandleResult.Continue(toolOutputs, interactionId) -> next loop sends function_result
            else Response contains model_output only (status = "completed")
                Orch->>DB: sendMessageUseCase(role = ASSISTANT, textContent)
                Orch->>Orch: _status = Idle & HandleResult.Stop
                DB-->>UI: Emit Assistant reply to Compose UI
                UI-->>User: Render natural language confirmation
            end
        end
    end
```

---

## 2. Live UI Test Trace Sequence Diagram (`GeminiProvider` Logcat — PID `6118`)

Below is the exact chronological execution captured from `GeminiProvider` (`2026-11-30 09:36:26.005` – `09:36:47.788` KST, `21.78s` total wall time across 4 API turns) when testing **`"set sleep timer 5 minutes"`** on Google TV (`24A0011590000084`):

1. **Turn 1 — L1 App Discovery (`09:36:26.005` – `09:36:30.751`)**: From the 3 available TV apps embedded in `expand_tool_description` (`com.android.systemui`, `com.google.android.apps.tv.launcherx`, `com.google.android.tungsten.setupwraith`), `gemini-4-hydrogen` selects `com.google.android.apps.tv.launcherx` and reads its instructions + 2 function summaries (`setSleepTimer`, `getSleepTimerState`).
2. **Turn 2 — L2 Function Schema Loading (`09:36:30.751` – `09:36:36.558`)**: `gemini-4-hydrogen` loads only `BaseLauncherXAppFunction#setSleepTimer` (`activeTools` grows from `5` → `6` tools).
3. **Turn 3 — Schema Reconciliation & `setSleepTimer` Execution (`09:36:36.558` – `09:36:42.901`)**: `gemini-4-hydrogen` uses `311` thought tokens to reconcile the L1 app instructions (*"set state to 'active'"*) against the L2 parameter schema (*"start new timer with state=\"new\""*), converts `"5 minutes"` to `300000` ms, and invokes `setSleepTimer(request={durationMs: 300000, state: "new"})` on Google TV `LauncherX`.
4. **Turn 4 — Natural Language Confirmation (`09:36:42.901` – `09:36:47.788`)**: `LauncherX` returns `{isSuccessful: true, isActive: true, isPaused: false, remainingTimeMs: 300000, totalTimeMs: 300000}` and `gemini-4-hydrogen` replies `"I've set a sleep timer for 5 minutes."`.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Orch as AgentOrchestrator + ToolDiscoveryTools
    participant GP as GeminiProviderImpl (PID 6118)
    participant Gemini as Gemini Interactions API (gemini-4-hydrogen)
    participant TV as Google TV LauncherX (com.google.android.apps.tv.launcherx)

    rect rgb(238, 247, 255)
        Note over User,Gemini: Turn 1 — L1 App Discovery (09:36:26.005 - 09:36:30.751)
        User->>Orch: "set sleep timer 5 minutes" (unscoped -> progressiveToolDisclosure=true)
        Orch->>GP: generateResponse(prevId=null, UserMessage("set sleep timer 5 minutes"), 5 tools)
        GP->>Gemini: POST /v1beta/interactions (3250B) [09:36:26.005]
        Note left of Gemini: Catalog in expand_tool_description: systemui, tv.launcherx, setupwraith
        Gemini-->>GP: 200 OK (1356B) id=...VzMtQW8 status="requires_action" [09:36:30.137, 4.13s]
        Note right of GP: in=789, cached=0, thought=79, out=37 | call_424338922922219907
        GP-->>Orch: ToolCall(expand_tool_description, {package_name: "com.google.android.apps.tv.launcherx"})
        Orch->>Orch: Read Google TV instructions + [setSleepTimer, getSleepTimerState] (0.61s)
    end

    rect rgb(255, 248, 236)
        Note over Orch,Gemini: Turn 2 — L2 Function Declaration Loading (09:36:30.751 - 09:36:36.558)
        Orch->>GP: generateResponse(prevId=...VzMtQW8, ToolResponse(call_424338922922219907), 5 tools)
        GP->>Gemini: POST /v1beta/interactions (5451B) prev_id=...VzMtQW8 [09:36:30.751]
        Gemini-->>GP: 200 OK (1270B) id=...UC0tX1ppQTg status="requires_action" [09:36:36.001, 5.25s]
        Note right of GP: in=1373, cached=0, thought=39, out=69 | call_16518793206463301834
        GP-->>Orch: ToolCall(expand_function_declarations, {package_name: "...launcherx", function_ids: ["...#setSleepTimer"]})
        Orch->>Orch: Append setSleepTimer schema to activeTools (5 -> 6 tools, 0.55s)
    end

    rect rgb(242, 252, 244)
        Note over Orch,TV: Turn 3 — Invoke Google TV setSleepTimer AppFunction (09:36:36.558 - 09:36:42.901)
        Orch->>GP: generateResponse(prevId=...UC0tX1ppQTg, ToolResponse(call_16518793206463301834), 6 tools)
        GP->>Gemini: POST /v1beta/interactions (4298B) prev_id=...UC0tX1ppQTg [09:36:36.558]
        Gemini-->>GP: 200 OK (2651B) id=...UGc3dUx5UWc status="requires_action" [09:36:42.604, 6.05s]
        Note right of GP: in=1703, cached=0, thought=311, out=56 | call_16453112401623134354
        GP-->>Orch: ToolCall(...#setSleepTimer, {request: {durationMs: 300000, state: "new"}})
        Orch->>TV: AppFunctionManager.executeAppFunction(setSleepTimer, {request: {durationMs: 300000, state: "new"}})
        TV-->>Orch: Data: {isSuccessful: true, isActive: true, isPaused: false, remainingTimeMs: 300000, totalTimeMs: 300000} (0.29s)
    end

    rect rgb(246, 242, 255)
        Note over User,Gemini: Turn 4 — Final Assistant Confirmation (09:36:42.901 - 09:36:47.788)
        Orch->>GP: generateResponse(prevId=...UGc3dUx5UWc, ToolResponse(call_16453112401623134354), 6 tools)
        GP->>Gemini: POST /v1beta/interactions (4243B) prev_id=...UGc3dUx5UWc [09:36:42.901]
        Gemini-->>GP: 200 OK (1208B) id=...UDZPVG5nQUU status="completed" [09:36:47.784, 4.88s]
        Note right of GP: in=2165, cached=0, thought=68, out=16
        GP-->>Orch: Text("I've set a sleep timer for 5 minutes.")
        Orch-->>User: Persist & display "I've set a sleep timer for 5 minutes."
    end
```

---

## 3. Local Server Sequence Diagrams (`LocalProviderImpl` ↔ `Ollama Server :11434`)

### 3.1 General Component ↔ Local Server Protocol Sequence Diagram

This diagram models the component-to-local-server interaction implemented across [`AgentOrchestrator.kt`](src/com/peyo/agent/domain/AgentOrchestrator.kt), [`ExecuteAppFunctionUseCase.kt`](src/com/peyo/agent/domain/appfunction/ExecuteAppFunctionUseCase.kt), [`ToolDiscoveryTools.kt`](src/com/peyo/agent/data/ToolDiscoveryTools.kt), [`LocalProviderImpl.kt`](src/com/peyo/agent/data/LocalProviderImpl.kt), and the local Ollama server (`http://192.168.102.61:11434`, configured via `BuildConfig.LOCAL_HOST_IP`). Unlike Gemini's server-side `previous_interaction_id` state, `LocalProviderImpl` stores normalized `messages` (including assistant `thinking` and `tool_calls`) in an in-memory LRU map (`interactionHistory`, `MAX_STORED_INTERACTIONS = 200`) keyed by generated UUIDs and replays `[system, ...priorMessages, newTurnMessages]` on every `POST /api/chat` call while Ollama automatically reuses prefix KV-cache (`prompt_eval_cached_count`).

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as AgentDemoScreen / ViewModel
    participant DB as RoomChatRepository
    participant Orch as AgentOrchestrator
    participant Exec as ExecuteAppFunctionUseCase
    participant Disc as AgentInternalTools / ToolDiscoveryTools
    participant AFM as Android AppFunctionManager
    participant Target as Google TV LauncherX (AppFunctionService)
    participant LP as LocalProviderImpl (Tag: LocalProvider)
    participant Ollama as Local Ollama Server (192.168.102.61:11434)

    rect rgb(240, 246, 255)
        Note over UI,Ollama: 1. App Startup — Local Ollama Model Discovery
        UI->>LP: getAvailableModels()
        LP->>Ollama: GET /api/tags (connect=5s, socket=10s)
        Ollama-->>LP: 200 OK { models: [{ name, capabilities: ["tools", ...] }] }
        LP-->>UI: Filter MODEL_LIST (gemma4:12b/e4b/e2b, qwen3.5:9b/4b/2b) supporting "tools"
    end

    rect rgb(245, 252, 245)
        Note over User,Ollama: 2. Multi-Turn Stateless HTTP + Client History Replay (/api/chat)
        User->>UI: Submit prompt ("set sleep timer 5 minutes")
        UI->>DB: Insert PENDING user MessageEntity
        DB-->>Orch: observePendingMessagesUseCase emits MessageEntity
        Orch->>Orch: GetAppFunctionsUseCase(includeImageGeneration=false, progressiveToolDisclosure=true)
        Orch->>Disc: buildTools(installedAppFunctions)
        Disc-->>Orch: activeTools = [getCurrentLocation, geocodeAddress, expand_tool_description, expand_function_declarations]

        loop While HandleResult == Continue
            Orch->>LP: generateResponse(previousInteractionId, llmInput, activeTools, modelName, serviceTier)
            LP->>LP: Filter generateImage & convert schemas via toStandardJsonSchema() (enums -> enum)
            LP->>LP: Lookup priorMessages = interactionHistory[previousInteractionId] ?: emptyList()
            LP->>LP: Build newTurnMessages (role="user" OR role="tool" with tool_call_id, tool_name, content)
            Note right of LP: Log.d("LocalProvider", "Local Request <len> <redactedJson>")
            LP->>Ollama: POST /api/chat { model, stream: false, options: { num_ctx: 32768 }, messages: [system, ...], tools }
            Ollama-->>LP: 200 OK { message: { role: "assistant", content, thinking?, tool_calls? }, prompt_eval_cached_count, ... }
            Note right of LP: Log.d("LocalProvider", "Local Response <len> <json>")
            LP->>LP: Parse Thought + Text + ToolCall / UnknownToolCall & normalize tool_calls
            LP->>LP: Save interactionHistory[newUuid] = conversationMessages + assistant(content, thinking, tool_calls)
            LP-->>Orch: LlmResponse.Success(interactionId = newUuid, parts)
            Orch->>DB: UpdateThread(interactionId = newUuid) & UpdateMessage(PROCESSED)

            alt Response contains ToolCall / UnknownToolCall
                Orch->>Orch: ConvertInputToAppFunctionDataUseCase(arguments)
                Orch->>Exec: invoke(matchingTool, appFunctionData, threadId)
                alt Internal Discovery Tool (packageName == "android")
                    Exec->>Disc: executeInternalTool(expand_tool_description | expand_function_declarations)
                    Disc-->>Exec: Data (L1) OR ToolsDiscovered (L2 -> append schemas to activeTools)
                    Exec-->>Orch: ExecuteAppFunctionResult
                else External AppFunction (com.google.android.apps.tv.launcherx)
                    Exec->>AFM: executeAppFunction(ExecuteAppFunctionRequest)
                    AFM->>Target: Bind & invoke setSleepTimer
                    Target-->>AFM: ExecuteAppFunctionResponse.Success(AppFunctionData)
                    AFM-->>Exec: Return AppFunctionData
                    Exec-->>Orch: ExecuteAppFunctionResult.Data(formattedJson)
                end
                Note over Orch: HandleResult.Continue(toolOutputs, newUuid)
            else Response contains Text only
                Orch->>DB: sendMessageUseCase(role = ASSISTANT, textContent)
                Orch->>Orch: _status = Idle & HandleResult.Stop
                DB-->>UI: Emit Assistant message
                UI-->>User: Display response
            end
        end
    end
```

### 3.2 Live UI Test Trace Sequence Diagram (`LocalProvider` Logcat — PID `6488`, `gemma4:e4b`)

Below is the exact chronological execution captured from `LocalProvider` (`2026-11-30 09:46:45.628` – `09:46:59.736` KST, **`14.11s` total wall time**, or **`8.55s` warm** excluding the `5.56s` initial VRAM model load) when testing **`"set sleep timer 5 minutes"`** against `gemma4:e4b` on the local Ollama server (`192.168.102.61:11434`):

1. **Turn 1 — Model Cold-Load & L1 App Discovery (`09:46:45.628` – `09:46:53.437`)**: `LocalProviderImpl` sends `4` tools (`generateImage` omitted) and `2` messages (`system`, `user`). Ollama loads `gemma4:e4b` in `5.56s`, evaluates `630` prompt tokens (`0.35s`), generates `147` tokens (`1.17s`), and calls `expand_tool_description("com.google.android.apps.tv.launcherx")` (`call_2c307ot0`).
2. **Turn 2 — KV-Cached History Replay & L2 Declaration Loading (`09:46:53.437` – `09:46:56.300`)**: `LocalProviderImpl` replays `4` messages (`system`, `user`, `assistant`, `tool`). Because `tools` (`4`) and prefix messages are unchanged, Ollama hits **746 / 1,248 cached prompt tokens** (`0.18s` prefill) and calls `expand_function_declarations` (`call_3pgmb6v1`) for **both** `setSleepTimer` and `getSleepTimerState` (`activeTools` grows `4` → `6`).
3. **Turn 3 — Tool-Prefix KV-Cache Shift & `setSleepTimer` Execution (`09:46:56.300` – `09:46:58.692`)**: Adding `2` new tool schemas near the top of Ollama's prompt template shifts tokens after the `system` prompt, dropping `prompt_eval_cached_count` to `117 / 1,845` (`0.54s` prefill). `gemma4:e4b` resolves the schema (`state="new"`, `durationMs=300000`) in `1.46s` and invokes `setSleepTimer` (`call_gxas8bhn`) on Google TV `LauncherX` (`0.29s`).
4. **Turn 4 — 95.6% KV-Cache Hit & Sub-Second Final Reply (`09:46:58.692` – `09:46:59.736`)**: With `tools` unchanged (`6` tools) across `8` messages, Ollama reuses **2,031 / 2,124 cached prompt tokens** (`88.7ms` prefill!) and generates `"Set! The sleep timer is now set for 5 minutes."` in **`0.97s`**.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Orch as AgentOrchestrator + ToolDiscoveryTools
    participant LP as LocalProviderImpl (PID 6488)
    participant Ollama as Local Ollama Server (192.168.102.61:11434 / gemma4:e4b)
    participant TV as Google TV LauncherX (com.google.android.apps.tv.launcherx)

    rect rgb(238, 247, 255)
        Note over User,Ollama: Turn 1 — Cold Load + L1 App Discovery (09:46:45.628 - 09:46:53.437)
        User->>Orch: "set sleep timer 5 minutes" (unscoped -> progressiveToolDisclosure=true)
        Orch->>LP: generateResponse(prevId=null, UserMessage("set sleep timer 5 minutes"), 4 tools)
        LP->>Ollama: POST /api/chat (2871B) msgs=2 [system, user], tools=4, num_ctx=32768 [09:46:45.628]
        Ollama-->>LP: 200 OK (964B) call_2c307ot0 [09:46:52.804, 7.18s HTTP / 7.09s server]
        Note right of LP: load=5.56s, in=630 (cached=0, 0.35s), out=147 (1.17s)
        LP->>LP: Save interactionHistory[uuid1] (msgs[1..2] + thinking)
        LP-->>Orch: Thought + ToolCall(expand_tool_description, {package_name: "com.google.android.apps.tv.launcherx"})
        Orch->>Orch: Read Google TV instructions + [setSleepTimer, getSleepTimerState] (0.63s)
    end

    rect rgb(255, 248, 236)
        Note over Orch,Ollama: Turn 2 — L2 Function Declaration Loading (09:46:53.437 - 09:46:56.300)
        Orch->>LP: generateResponse(prevId=uuid1, ToolResponse(call_2c307ot0), 4 tools)
        LP->>Ollama: POST /api/chat (5657B) msgs=4 [system..tool_1], tools=4 [09:46:53.437]
        Ollama-->>LP: 200 OK (1399B) call_3pgmb6v1 [09:46:55.748, 2.31s HTTP / 2.24s server]
        Note right of LP: load=1.2ms, in=1248 (cached=746, 0.18s), out=282 (2.05s)
        LP->>LP: Save interactionHistory[uuid2] (msgs[1..4] + thinking)
        LP-->>Orch: Thought + ToolCall(expand_function_declarations, {function_ids: [setSleepTimer, getSleepTimerState]})
        Orch->>Orch: Append both schemas via toStandardJsonSchema() (4 -> 6 tools, 0.55s)
    end

    rect rgb(242, 252, 244)
        Note over Orch,TV: Turn 3 — Invoke Google TV setSleepTimer AppFunction (09:46:56.300 - 09:46:58.692)
        Orch->>LP: generateResponse(prevId=uuid2, ToolResponse(call_3pgmb6v1), 6 tools)
        LP->>Ollama: POST /api/chat (8065B) msgs=6 [system..tool_2], tools=6 [09:46:56.300]
        Note left of Ollama: tools changed (4 -> 6) -> KV-cache invalidated after system (cached=117)
        Ollama-->>LP: 200 OK (1035B) call_gxas8bhn [09:46:58.398, 2.10s HTTP / 2.02s server]
        Note right of LP: load=2.1ms, in=1845 (cached=117, 0.54s), out=187 (1.46s)
        LP->>LP: Save interactionHistory[uuid3] (msgs[1..6] + thinking)
        LP-->>Orch: Thought + ToolCall(...#setSleepTimer, {request: {durationMs: 300000, state: "new"}})
        Orch->>TV: AppFunctionManager.executeAppFunction(setSleepTimer, {request: {durationMs: 300000, state: "new"}})
        TV-->>Orch: Data: {isSuccessful: true, isActive: true, isPaused: false, remainingTimeMs: 300000, totalTimeMs: 300000} (0.29s)
    end

    rect rgb(246, 242, 255)
        Note over User,Ollama: Turn 4 — 95.6% KV-Cached Final Reply (09:46:58.692 - 09:46:59.736)
        Orch->>LP: generateResponse(prevId=uuid3, ToolResponse(call_gxas8bhn), 6 tools)
        LP->>Ollama: POST /api/chat (9103B) msgs=8 [system..tool_3], tools=6 [09:46:58.692]
        Ollama-->>LP: 200 OK (681B) done_reason="stop" [09:46:59.736, 1.04s HTTP / 0.97s server]
        Note right of LP: load=3.2ms, in=2124 (cached=2031, 0.089s), out=91 (0.86s)
        LP->>LP: Save interactionHistory[uuid4] (msgs[1..8] + thinking)
        LP-->>Orch: Thought + Text("Set! The sleep timer is now set for 5 minutes.")
        Orch-->>User: Persist & display "Set! The sleep timer is now set for 5 minutes."
    end
```

---

## 4. Key Observations: Cloud `GeminiProvider` vs. Local `LocalProvider` on Google TV

| Aspect | `GeminiProvider` (`gemini-4-hydrogen`, PID `6118`) | `LocalProvider` (`gemma4:e4b` on Ollama `:11434`, PID `6488`) | Source Reference |
| :--- | :--- | :--- | :--- |
| **Total Wall-Clock Latency** | **21.78s** (`20.31s` across 4 cloud API calls + `1.45s` local) | **14.11s** (`8.55s` warm! `5.56s` cold VRAM load + `7.07s` across 4 inferences + `1.47s` local) | [`GeminiProviderImpl.kt`](src/com/peyo/agent/data/GeminiProviderImpl.kt), [`LocalProviderImpl.kt`](src/com/peyo/agent/data/LocalProviderImpl.kt) |
| **Per-Turn Server Latency** | `4.13s` → `5.25s` → `6.05s` → `4.88s` | `7.09s` (`1.52s` compute + `5.56s` load) → `2.24s` → `2.02s` → **`0.97s`** | [`LocalProviderImpl.kt`](src/com/peyo/agent/data/LocalProviderImpl.kt) |
| **Conversation State & KV-Caching** | Server-side `previous_interaction_id`; `total_cached_tokens = 0` on all 4 turns (below implicit cache threshold). | Client-side `interactionHistory[uuid]` replay (`2871B` → `9103B`); Ollama KV-cache hit **`746/1248`** (Turn 2) and **`2031/2124` (`95.6%`, `88.7ms` prefill)** (Turn 4). | [`LocalProviderImpl.kt`](src/com/peyo/agent/data/LocalProviderImpl.kt) |
| **Progressive Disclosure KV-Cache Invalidation** | N/A (`cached=0` throughout) | On Turn 3, expanding `tools` (`4` → `6`) mutated Ollama's top-of-prompt tool block, dropping `prompt_eval_cached_count` from `746` to `117` (only `system` remained cached). | [`LocalProviderImpl.kt`](src/com/peyo/agent/data/LocalProviderImpl.kt), [`AgentOrchestrator.kt`](src/com/peyo/agent/domain/AgentOrchestrator.kt) |
| **L2 Tool Selection Breadth** | Loaded only `setSleepTimer` (`5` → `6` tools, includes `generateImage`). | Loaded both `setSleepTimer` and `getSleepTimerState` (`4` → `6` tools, `generateImage` excluded). | [`ToolDiscoveryTools.kt`](src/com/peyo/agent/data/ToolDiscoveryTools.kt), [`LocalProviderImpl.kt`](src/com/peyo/agent/data/LocalProviderImpl.kt) |
| **Reasoning & Schema Conflict Resolution** | Returned opaque signed `thought` step (`311` tokens on Turn 3); resolved L1 (`state='active'`) vs. L2 (`state="new"`) conflict accurately. | Returned plain-text `message.thinking` (persisted back into `interactionHistory` assistant turns); also resolved `state="new"` and `$5 \times 60 \times 1000 = 300000$` ms cleanly. | [`GeminiProviderImpl.kt`](src/com/peyo/agent/data/GeminiProviderImpl.kt), [`LocalProviderImpl.kt`](src/com/peyo/agent/data/LocalProviderImpl.kt) |
