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
```
