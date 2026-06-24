# Central File Intake — Detailed Data Flow

```mermaid
flowchart TD
    Start([Loader Service Wakes Up<br/>on Schedule]) --> ScanFolder["Scan Incoming Folder"]
    ScanFolder --> FilesFound{Files Found?}

    FilesFound -->|No| Sleep([Sleep Until Next Cycle])
    FilesFound -->|Yes| NextFile["Pick Next Unprocessed File"]

    NextFile --> Stable{"File Stable?<br/>(not being written)"}
    Stable -->|No| Skip["Skip — Retry Next Cycle"]
    Skip --> MoreFiles

    Stable -->|Yes| CalcHash["Calculate File Hash (SHA-256)"]
    CalcHash --> DupCheck{"Hash Already<br/>in Database?"}

    DupCheck -->|Yes| MarkSkipped["Mark File: Skipped<br/>(duplicate)"]
    MarkSkipped --> MoveSkipped["Move to Archive<br/>(skipped subfolder)"]
    MoveSkipped --> MoreFiles

    DupCheck -->|No| CreateRecord["Create pricebook_file Record<br/>Status: Received"]
    CreateRecord --> ValidateName{"Valid File Name<br/>& Format?"}

    ValidateName -->|No| MarkFailed1["Status: Failed<br/>Record error message"]
    MarkFailed1 --> MoveToFailed["Move to Archive<br/>(failed subfolder)"]
    MoveToFailed --> MoreFiles

    ValidateName -->|Yes| SetLoading["Status: Loading"]
    SetLoading --> ParseFile["Parse File Contents"]
    ParseFile --> ParseOK{Parse Successful?}

    ParseOK -->|No| MarkFailed2["Status: Failed<br/>Record parse errors"]
    MarkFailed2 --> MoveToFailed2["Move to Archive<br/>(failed subfolder)"]
    MoveToFailed2 --> MoreFiles

    ParseOK -->|Yes| BeginTxn["Begin DB Transaction"]
    BeginTxn --> InsertItems["Insert pricebook_item rows"]
    InsertItems --> InsertPromos["Insert pricebook_promotion rows<br/>(if applicable)"]
    InsertPromos --> CreateBatch["Create pricebook_batch<br/>Status: Pending"]
    CreateBatch --> CommitTxn{"Commit Transaction"}

    CommitTxn -->|Fail| Rollback["Rollback Transaction"]
    Rollback --> MarkFailed3["Status: Failed<br/>Record DB error"]
    MarkFailed3 --> MoveToFailed3["Move to Archive<br/>(failed subfolder)"]
    MoveToFailed3 --> MoreFiles

    CommitTxn -->|Success| MarkLoaded["Status: Loaded"]
    MarkLoaded --> ArchiveFile["Move to Archive<br/>(loaded subfolder)"]
    ArchiveFile --> SetArchived["Status: Archived"]
    SetArchived --> MoreFiles{More Files?}

    MoreFiles -->|Yes| NextFile
    MoreFiles -->|No| Sleep

    style Start fill:#4CAF50,color:#fff
    style Sleep fill:#9E9E9E,color:#fff
    style MarkFailed1 fill:#f44336,color:#fff
    style MarkFailed2 fill:#f44336,color:#fff
    style MarkFailed3 fill:#f44336,color:#fff
    style MarkSkipped fill:#FF9800,color:#fff
    style MarkLoaded fill:#4CAF50,color:#fff
    style SetArchived fill:#2196F3,color:#fff

    %% ---- Readable defaults for plain process + decision nodes ----
    classDef default fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#212121,font-size:18px;
    classDef decision fill:#FFB300,stroke:#FF6F00,stroke-width:2px,color:#212121,font-size:18px;
    class FilesFound,Stable,DupCheck,ValidateName,ParseOK,CommitTxn,MoreFiles decision;
```

## File Status Transitions

```mermaid
stateDiagram-v2
    [*] --> Received : File detected in incoming folder
    Received --> Loading : Validation passed, begin parse
    Received --> Failed : Invalid name or format
    Received --> Skipped : Duplicate hash detected
    Loading --> Loaded : Parse + DB insert succeeded
    Loading --> Failed : Parse error or DB failure
    Loaded --> Archived : Original file moved to archive
    Skipped --> Archived : File moved to skipped archive
    Failed --> Archived : File moved to failed archive
    Archived --> Superseded : Newer file for same effective date loaded

    classDef ok fill:#2E7D32,stroke:#1B5E20,color:#ffffff,font-size:18px;
    classDef fail fill:#C62828,stroke:#8E0000,color:#ffffff,font-size:18px;
    classDef warn fill:#EF6C00,stroke:#B53D00,color:#ffffff,font-size:18px;
    classDef info fill:#1565C0,stroke:#0D47A1,color:#ffffff,font-size:18px;
    classDef done fill:#546E7A,stroke:#37474F,color:#ffffff,font-size:18px;
    class Loaded ok;
    class Failed fail;
    class Skipped warn;
    class Archived info;
    class Superseded done;
```
