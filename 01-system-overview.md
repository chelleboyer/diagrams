# System Overview — End-to-End Data Flow

```mermaid
flowchart TB
    subgraph External["External Systems"]
        PBGen["Existing Pricebook<br/>Generation Process"]
        POS["POS System"]
    end

    subgraph Central["Central Infrastructure"]
        Drop["File Pickup Location<br/>(Network Share / SFTP)"]
        Archive["File Archive"]

        subgraph LoaderService["Loader Service (.NET Worker)"]
            Scan["Scan Incoming Folder"]
            Validate["Validate & Parse File"]
            Load["Load to Database"]
        end

        subgraph DB["SQL Server"]
            TFile["pricebook_file"]
            TBatch["pricebook_batch"]
            TItem["pricebook_item"]
            TPromo["pricebook_promotion"]
            TStatus["store_pricebook_status"]
            TLog["store_pricebook_event_log"]
        end

        subgraph API["Store Update API (ASP.NET Core)"]
            CheckEP["GET /stores/{id}/pricebook/latest"]
            DownloadEP["GET /stores/{id}/pricebook/{batchId}/download"]
            StatusEP["POST /stores/{id}/pricebook/{batchId}/status"]
        end

        subgraph AdminUI["Admin Interface"]
            FileView["Pricebook Files View"]
            BatchView["Batches View"]
            StoreView["Store Status View"]
            ErrorView["Error Review"]
        end
    end

    subgraph Store["Store Location"]
        subgraph StoreApp["Store-Side App (.NET Worker)"]
            CheckUpdate["Check for Updates"]
            Download["Download Batch Data"]
            GenNAXML["Generate NAXML Files"]
            PlaceFiles["Place in POS Import Folder"]
            Report["Report Status"]
        end
        Config["Local Config<br/>(store #, paths, API URL)"]
        ImportFolder["POS Import Folder"]
    end

    PBGen -->|"Drops generated files"| Drop
    Drop --> Scan
    Scan --> Validate
    Validate --> Load
    Load --> DB
    Validate -->|"Archive original"| Archive
    Load -->|"Creates batch"| TBatch

    AdminUI -->|"Read/Write"| DB
    API -->|"Query"| DB

    Config --> CheckUpdate
    CheckUpdate -->|"HTTP GET"| CheckEP
    Download -->|"HTTP GET"| DownloadEP
    Report -->|"HTTP POST"| StatusEP

    CheckUpdate --> Download
    Download --> GenNAXML
    GenNAXML --> PlaceFiles
    PlaceFiles --> ImportFolder
    PlaceFiles --> Report

    ImportFolder -->|"POS imports files"| POS

    style Central fill:#e8f4f8,stroke:#2196F3
    style Store fill:#f3e8f4,stroke:#9C27B0
    style External fill:#f4f4e8,stroke:#FF9800
```
