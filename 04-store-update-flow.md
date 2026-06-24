# Store-Side Update — Data Flow

```mermaid
flowchart TD
    Start([Store App Wakes Up<br/>on Schedule]) --> ReadConfig["Read Local Config<br/>(store #, API URL, paths)"]

    ReadConfig --> CallCheck["GET /api/stores/{storeNumber}/pricebook/latest"]
    CallCheck --> APIAvail{API Reachable?}

    APIAvail -->|No| LogRetry["Log: API unavailable<br/>Will retry next cycle"]
    LogRetry --> Sleep([Sleep Until Next Cycle])

    APIAvail -->|Yes| HasUpdate{"Response:<br/>hasUpdate = true?"}
    HasUpdate -->|No| LogSkip["Log: No new update available"]
    LogSkip --> ReportChecked["POST status: Checked"]
    ReportChecked --> Sleep

    HasUpdate -->|Yes| CompareBatch{"latestBatchId ><br/>lastProcessedBatchId?"}
    CompareBatch -->|No| LogCurrent["Log: Already current"]
    LogCurrent --> Sleep

    CompareBatch -->|Yes| CallDownload["GET /api/stores/{storeNumber}/pricebook/{batchId}/download"]
    CallDownload --> DownloadOK{Download Successful?}

    DownloadOK -->|No| LogDownloadFail["Log: Download failed"]
    LogDownloadFail --> ReportFailed1["POST status: Failed<br/>message: download error"]
    ReportFailed1 --> Sleep

    DownloadOK -->|Yes| ReportDownloaded["POST status: Downloaded"]
    ReportDownloaded --> GenNAXML["Generate NAXML Files<br/>in Working Folder"]
    GenNAXML --> GenOK{Generation Successful?}

    GenOK -->|No| LogGenFail["Log: NAXML generation failed"]
    LogGenFail --> ReportFailed2["POST status: Failed<br/>message: generation error"]
    ReportFailed2 --> Sleep

    GenOK -->|Yes| ValidateFiles{"Required NAXML<br/>Files Created?"}
    ValidateFiles -->|No| LogValidFail["Log: Missing expected files"]
    LogValidFail --> ReportFailed3["POST status: Failed<br/>message: validation error"]
    ReportFailed3 --> Sleep

    ValidateFiles -->|Yes| CheckPOSFolder{"POS Import Folder<br/>Accessible?"}
    CheckPOSFolder -->|No| LogFolderFail["Log: POS folder unavailable"]
    LogFolderFail --> ReportFailed4["POST status: Failed<br/>message: folder error"]
    ReportFailed4 --> Sleep

    CheckPOSFolder -->|Yes| MoveFiles["Move NAXML Files<br/>to POS Import Folder"]
    MoveFiles --> ArchiveLocal["Archive NAXML Files<br/>Locally"]
    ArchiveLocal --> UpdateLocal["Update Local State<br/>lastProcessedBatchId = batchId"]
    UpdateLocal --> ReportSuccess["POST status: ImportFolderUpdated"]
    ReportSuccess --> LogSuccess["Log: Update complete"]
    LogSuccess --> Sleep

    style Start fill:#9C27B0,color:#fff
    style Sleep fill:#9E9E9E,color:#fff
    style ReportSuccess fill:#4CAF50,color:#fff
    style ReportFailed1 fill:#f44336,color:#fff
    style ReportFailed2 fill:#f44336,color:#fff
    style ReportFailed3 fill:#f44336,color:#fff
    style ReportFailed4 fill:#f44336,color:#fff

    %% ---- Readable defaults for plain process + decision nodes ----
    classDef default fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#212121,font-size:18px;
    classDef decision fill:#FFB300,stroke:#FF6F00,stroke-width:2px,color:#212121,font-size:18px;
    class APIAvail,HasUpdate,CompareBatch,DownloadOK,GenOK,ValidateFiles,CheckPOSFolder decision;
```

## Store Event Status Transitions

```mermaid
stateDiagram-v2
    [*] --> Checked : Store checked for updates
    Checked --> Skipped : No new batch available
    Checked --> Downloaded : Batch data downloaded
    Downloaded --> Generated : NAXML files created
    Generated --> ImportFolderUpdated : Files placed in POS folder
    
    Checked --> Failed : API error
    Downloaded --> Failed : Generation error
    Generated --> Failed : File move error

    classDef ok fill:#2E7D32,stroke:#1B5E20,color:#ffffff,font-size:18px;
    classDef fail fill:#C62828,stroke:#8E0000,color:#ffffff,font-size:18px;
    classDef warn fill:#EF6C00,stroke:#B53D00,color:#ffffff,font-size:18px;
    classDef info fill:#1565C0,stroke:#0D47A1,color:#ffffff,font-size:18px;
    class Downloaded info;
    class Generated ok;
    class ImportFolderUpdated ok;
    class Skipped warn;
    class Failed fail;
```
