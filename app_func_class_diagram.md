# High-Level Package & Dependency Architecture (`com.peyo.agent`)

> Derived strictly from Kotlin source declarations (`package` and `import` statements across the 60 `.kt` files in `src/`).

---

## 1. High-Level Layered Package & External Dependency Diagram

This view groups the 15 Kotlin packages into architectural layers and shows primary inter-layer dependencies alongside external framework/library packages imported directly by the Kotlin code.

```mermaid
flowchart TB
    subgraph Entry["Entry & Bootstrap Layer"]
        PkgRoot["«package» com.peyo.agent"]
    end

    subgraph DI["Dependency Injection Layer"]
        PkgDI["«package» com.peyo.agent.di"]
    end

    subgraph UI["Presentation / UI Layer (com.peyo.agent.ui.*)"]
        PkgDemo["«package» ui.screens.agentdemo"]
        PkgMain["«package» ui.screens.main"]
        PkgDebug["«package» ui.screens.debugging"]
        PkgTheme["«package» ui.theme"]
    end

    subgraph Domain["Domain Layer (com.peyo.agent.domain.*)"]
        PkgDomCore["«package» domain"]
        PkgDomApf["«package» domain.appfunction"]
        PkgDomChat["«package» domain.chat"]
        PkgDomPi["«package» domain.pendingintent"]
        PkgDomConsent["«package» domain.appinteraction"]
    end

    subgraph Data["Data & Persistence Layer (com.peyo.agent.data.*)"]
        PkgData["«package» data"]
        PkgDb["«package» data.db"]
        PkgDao["«package» data.db.dao"]
        PkgEntities["«package» data.db.entities"]
    end

    subgraph Ext["External Packages (Imported in Kotlin)"]
        ExtCompose["«external» androidx.compose / lifecycle / coil"]
        ExtHilt["«external» dagger.hilt / javax.inject"]
        ExtApf["«external» androidx.appfunctions"]
        ExtStore["«external» androidx.room / androidx.datastore"]
        ExtNet["«external» io.ktor.client / kotlinx.serialization"]
    end

    %% Entry & UI wiring
    PkgRoot -.->|"«import»"| PkgDemo
    PkgRoot -.->|"«import»"| PkgTheme
    PkgDemo -.->|"«import»"| PkgMain
    PkgDemo -.->|"«import»"| PkgDebug
    PkgMain -.->|"«import»"| PkgTheme

    %% UI -> Domain & Shared Data Models
    PkgDemo -.->|"«import»"| PkgDomCore
    PkgDemo -.->|"«import»"| PkgDomChat
    PkgDemo -.->|"«import»"| PkgDomApf
    PkgDemo -.->|"«import»"| PkgDomPi
    PkgDemo -.->|"«import» SettingsRepository, LlmModel"| PkgData
    PkgDemo -.->|"«import» ThreadEntity, MessageEntity"| PkgEntities

    %% Domain internal orchestration
    PkgDomCore -.->|"«import»"| PkgDomApf
    PkgDomCore -.->|"«import»"| PkgDomChat
    PkgDomCore -.->|"«import»"| PkgDomPi
    PkgDomApf -.->|"«import» ToolOutputImage"| PkgDomCore

    %% Domain <-> Data (Ports, Repositories & Shared Entities)
    PkgDomCore -.->|"«import» Repos & InternalTools"| PkgData
    PkgDomApf -.->|"«import» Helpers, Settings, InternalTools"| PkgData
    PkgDomChat -.->|"«import» ChatRepository, LlmModel"| PkgData
    PkgDomPi -.->|"«import» PendingIntentRepository"| PkgData
    PkgDomCore -.->|"«import»"| PkgEntities
    PkgDomChat -.->|"«import»"| PkgEntities
    PkgDomApf -.->|"«import» MessageAttachment"| PkgEntities
    PkgData -.->|"«realize» LlmProvider, LlmProviderFactory"| PkgDomCore
    PkgData -.->|"«realize» ToolConverter & Result"| PkgDomApf

    %% Data & DB internal dependencies
    PkgData -.->|"«import»"| PkgDao
    PkgData -.->|"«import»"| PkgEntities
    PkgDb -.->|"«import»"| PkgDao
    PkgDb -.->|"«import»"| PkgEntities
    PkgDb -.->|"«import» LlmModelConverter"| PkgData
    PkgDao -.->|"«import»"| PkgEntities
    PkgDao -.->|"«import» LlmModel"| PkgData
    PkgEntities -.->|"«import» LlmModel"| PkgData

    %% DI Wiring
    PkgDI -.->|"«bind»"| PkgDomCore
    PkgDI -.->|"«bind / provide»"| PkgData
    PkgDI -.->|"«provide»"| PkgDb
    PkgDI -.->|"«provide»"| PkgDao

    %% Key External Package Dependencies
    UI -.->|"«import»"| ExtCompose
    DI -.->|"«import»"| ExtHilt
    PkgDI -.->|"«provide»"| ExtApf
    PkgDI -.->|"«provide»"| ExtStore
    PkgDI -.->|"«provide»"| ExtNet
    PkgDomCore -.->|"«import»"| ExtApf
    PkgDomApf -.->|"«import»"| ExtApf
    PkgData -.->|"«import»"| ExtApf
    PkgData -.->|"«import»"| ExtNet
    PkgData -.->|"«import»"| ExtStore
    PkgDb -.->|"«import»"| ExtStore
```

---

## 2. Detailed Internal UML Package Dependency Graph (`com.peyo.agent.*`)

Shows exact package-level UML dependencies (`«import»`, `«realize»`, `«bind»`, `«provide»`) across all internal packages in `com.peyo.agent`, highlighting interface inversion vs. shared-contract dependencies.

```mermaid
classDiagram
    direction TB

    class com_peyo_agent {
        <<package>>
        +AppFunctionsApplication
        +MainActivity
        +ShellIdentityInstrumentation
    }

    class com_peyo_agent_di {
        <<package>>
        +DataModule
        +AppFunctionModule
    }

    class ui_screens_agentdemo {
        <<package>>
        +AgentDemoScreenKt
        +AgentDemoViewModel
        +AgentUiState
        +AgentUiEvent
        +InlineAppScopingVisualTransformation
    }

    class ui_screens_main {
        <<package>>
        +StatusWarningDialogKt
    }

    class ui_screens_debugging {
        <<package>>
        +LazyExposedDropdownMenuKt
    }

    class ui_theme {
        <<package>>
        +ApfAgentTheme
    }

    class domain {
        <<package>>
        +AgentOrchestrator
        +AgentStatus
        +LlmProvider
        +LlmProviderFactory
        +LlmInput
        +LlmResponse
        +ToolOutput
    }

    class domain_appfunction {
        <<package>>
        +ExecuteAppFunctionUseCase
        +GetAppFunctionsUseCase
        +GetAppFunctionStatesUseCase
        +GetInstalledAppsUseCase
        +GrantAppFunctionUriPermissionsUseCase
        +ConvertAppFunctionDataToJsonUseCase
        +ConvertInputToAppFunctionDataUseCase
        +ResolveRemoteFileToLocalUriUseCase
        +LoadResultImagesUseCase
        +ToolConverter~T~
        +AppFunctionExceptionFormatter
        +AppInfo
    }

    class domain_chat {
        <<package>>
        +GetChatHistoryUseCase
        +ManageThreadsUseCase
        +ObservePendingMessagesUseCase
        +SendMessageUseCase
        +UpdateMessageUseCase
        +UpdateThreadUseCase
    }

    class domain_pendingintent {
        <<package>>
        +SavePendingIntentUseCase
        +ConsumePendingIntentUseCase
        +ObserveActivePendingIntentsUseCase
        +LaunchPendingIntentUseCase
    }

    class domain_appinteraction {
        <<package>>
        +HandleUserConsentUseCase
    }

    class data {
        <<package>>
        +ChatRepository
        +RoomChatRepository
        +SettingsRepository
        +DataStoreSettingsRepository
        +PendingIntentRepository
        +InMemoryPendingIntentRepository
        +LlmProviderFactoryImpl
        +GeminiProviderImpl
        +GeminiToolConverter
        +AgentInternalTools
        +ToolDiscoveryTools
        +FileDownloadHelper
        +ResultImageReader
        +LlmModel
        +LlmProviderName
        +ServiceTier
    }

    class data_db {
        <<package>>
        +AppDatabase
    }

    class data_db_dao {
        <<package>>
        +ChatDao
    }

    class data_db_entities {
        <<package>>
        +ThreadEntity
        +MessageEntity
        +MessageAttachment
        +MessageRole
        +MessageProcessingStatus
    }

    %% Entry & UI
    com_peyo_agent ..> ui_screens_agentdemo : import
    com_peyo_agent ..> ui_theme : import
    ui_screens_agentdemo ..> com_peyo_agent : import MainActivity constants
    ui_screens_agentdemo ..> ui_screens_main : import
    ui_screens_agentdemo ..> ui_screens_debugging : import
    ui_screens_main ..> ui_theme : import

    %% UI -> Domain & Data
    ui_screens_agentdemo ..> domain : import
    ui_screens_agentdemo ..> domain_appfunction : import
    ui_screens_agentdemo ..> domain_chat : import
    ui_screens_agentdemo ..> domain_pendingintent : import
    ui_screens_agentdemo ..> data : import SettingsRepository, LlmModel
    ui_screens_agentdemo ..> data_db_entities : import ThreadEntity, MessageEntity

    %% Domain internal
    domain ..> domain_appfunction : import
    domain ..> domain_chat : import
    domain ..> domain_pendingintent : import
    domain_appfunction ..> domain : import ToolOutputImage

    %% Domain <-> Data
    domain ..> data : import SettingsRepository, AgentInternalTools, LlmModel
    domain ..> data_db_entities : import ThreadEntity, MessageEntity
    domain_appfunction ..> data : import Helpers, SettingsRepository, AgentInternalTools
    domain_appfunction ..> data_db_entities : import MessageAttachment
    domain_chat ..> data : import ChatRepository, LlmModel
    domain_chat ..> data_db_entities : import ThreadEntity, MessageEntity
    domain_pendingintent ..> data : import PendingIntentRepository
    data ..|> domain : realize LlmProvider, LlmProviderFactory
    data ..|> domain_appfunction : realize ToolConverter

    %% Data <-> DB
    data ..> data_db_dao : import ChatDao
    data ..> data_db_entities : import Entities
    data_db ..> data_db_dao : import ChatDao
    data_db ..> data_db_entities : import Entities & Converters
    data_db ..> data : import LlmModelConverter
    data_db_dao ..> data_db_entities : import Entities
    data_db_dao ..> data : import LlmModel
    data_db_entities ..> data : import LlmModel

    %% DI
    com_peyo_agent_di ..> domain : bind LlmProviderFactory
    com_peyo_agent_di ..> data : bind/provide Repos & Helpers
    com_peyo_agent_di ..> data_db : provide AppDatabase
    com_peyo_agent_di ..> data_db_dao : provide ChatDao
```

---

## 3. Package Inventory & Dependency Matrix

| Layer | Kotlin Package | Files | Internal Package Dependencies (`com.peyo.agent.*`) | Key External Imports |
| :--- | :--- | :---: | :--- | :--- |
| **Entry** | `com.peyo.agent` | 3 | `ui.screens.agentdemo`, `ui.theme` | `android.app`, `androidx.activity`, `androidx.compose`, `dagger.hilt` |
| **DI** | `com.peyo.agent.di` | 2 | `domain`, `data`, `data.db`, `data.db.dao` | `dagger.hilt`, `androidx.appfunctions`, `androidx.room`, `androidx.datastore`, `io.ktor.client`, `kotlinx.serialization` |
| **UI** | `com.peyo.agent.ui.screens.agentdemo` | 3 | `com.peyo.agent`, `ui.screens.main`, `ui.screens.debugging`, `domain`, `domain.appfunction`, `domain.chat`, `domain.pendingintent`, `data`, `data.db.entities` | `androidx.compose`, `androidx.lifecycle`, `dagger.hilt`, `coil`, `com.mikepenz.markdown`, `kotlinx.coroutines` |
| **UI** | `com.peyo.agent.ui.screens.main` | 1 | `ui.theme` | `androidx.compose` |
| **UI** | `com.peyo.agent.ui.screens.debugging` | 1 | *(none)* | `androidx.compose` |
| **UI** | `com.peyo.agent.ui.theme` | 1 | *(none)* | `androidx.compose` |
| **Domain** | `com.peyo.agent.domain` | 7 | `domain.appfunction`, `domain.chat`, `domain.pendingintent`, `data`, `data.db.entities` | `androidx.appfunctions`, `kotlinx.coroutines`, `kotlinx.serialization`, `javax.inject` |
| **Domain** | `com.peyo.agent.domain.appfunction` | 13 | `domain`, `data`, `data.db.entities` | `androidx.appfunctions`, `dagger.hilt`, `kotlinx.coroutines`, `kotlinx.serialization`, `org.json` |
| **Domain** | `com.peyo.agent.domain.chat` | 6 | `data`, `data.db.entities` | `kotlinx.coroutines`, `javax.inject` |
| **Domain** | `com.peyo.agent.domain.pendingintent` | 4 | `data` | `android.app`, `dagger.hilt`, `kotlinx.coroutines` |
| **Domain** | `com.peyo.agent.domain.appinteraction` | 1 | *(none)* | `android.content`, `dagger.hilt`, `javax.inject` |
| **Data** | `com.peyo.agent.data` | 15 | `domain`, `domain.appfunction`, `data.db.dao`, `data.db.entities` | `androidx.appfunctions`, `androidx.datastore`, `androidx.room`, `io.ktor.client`, `kotlinx.coroutines`, `kotlinx.serialization`, `dagger.hilt` |
| **Data** | `com.peyo.agent.data.db` | 1 | `data`, `data.db.dao`, `data.db.entities` | `androidx.room` |
| **Data** | `com.peyo.agent.data.db.dao` | 1 | `data`, `data.db.entities` | `androidx.room`, `kotlinx.coroutines` |
| **Data** | `com.peyo.agent.data.db.entities` | 2 | `data` | `androidx.room`, `kotlinx.serialization` |

---

## 4. Architectural Notes Observable from Kotlin Source

1. **Hybrid Dependency Direction (`domain` ↔ `data`)**:
   - **Dependency Inversion** is used for LLM contracts: `LlmProvider`, `LlmProviderFactory` (`com.peyo.agent.domain`), and `ToolConverter<T>` (`com.peyo.agent.domain.appfunction`) are declared in the Domain layer and realized in `com.peyo.agent.data` (`GeminiProviderImpl`, `LlmProviderFactoryImpl`, `GeminiToolConverter`).
   - **Pragmatic Data-Owned Contracts**: Repository interfaces (`ChatRepository`, `SettingsRepository`, `PendingIntentRepository`), media I/O ports (`FileDownloadHelper`, `ResultImageReader`), internal tool handlers (`AgentInternalTools`, `ToolDiscoveryTools`), and Room persistence models (`ThreadEntity`, `MessageEntity`) live in `com.peyo.agent.data` / `data.db.entities` and are imported directly by `domain` and `ui`.
2. **Bidirectional Sub-package Cycle (`data` ↔ `data.db.*`)**:
   - `LlmModel` and `LlmModelConverter` are defined in `com.peyo.agent.data` (`LlmProviderName.kt`) and imported by `data.db`, `data.db.dao`, and `data.db.entities`, while `RoomChatRepository` in `data` imports `ChatDao` and `data.db.entities`.
3. **Package Declaration vs. File Path (`Theme.kt`)**:
   - `src/com/peyo/agent/Theme.kt` resides in the root source folder on disk, while its Kotlin declaration is `package com.peyo.agent.ui.theme`.
4. **Standalone Consent UseCase (`domain.appinteraction`)**:
   - `HandleUserConsentUseCase` has no incoming Kotlin imports from other packages yet (annotated with a `TODO` to connect to the chat/UI consent flow).
