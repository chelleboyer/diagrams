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

    %% ---- Node color classes (high-contrast, white text on solid fills) ----
    classDef external fill:#E65100,stroke:#BF360C,stroke-width:2px,color:#ffffff,font-size:18px;
    classDef storage  fill:#455A64,stroke:#263238,stroke-width:2px,color:#ffffff,font-size:18px;
    classDef process  fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#ffffff,font-size:18px;
    classDef db       fill:#1565C0,stroke:#0D47A1,stroke-width:2px,color:#ffffff,font-size:18px;
    classDef api      fill:#00838F,stroke:#006064,stroke-width:2px,color:#ffffff,font-size:18px;
    classDef admin    fill:#6A1B9A,stroke:#4A148C,stroke-width:2px,color:#ffffff,font-size:18px;
    classDef store    fill:#AD1457,stroke:#880E4F,stroke-width:2px,color:#ffffff,font-size:18px;

    class PBGen,POS external;
    class Drop,Archive,Config,ImportFolder storage;
    class Scan,Validate,Load process;
    class TFile,TBatch,TItem,TPromo,TStatus,TLog db;
    class CheckEP,DownloadEP,StatusEP api;
    class FileView,BatchView,StoreView,ErrorView admin;
    class CheckUpdate,Download,GenNAXML,PlaceFiles,Report store;

    %% ---- Subgraph container styling (darker borders, readable labels) ----
    style Central fill:#E3F2FD,stroke:#1565C0,stroke-width:3px,color:#0D47A1
    style Store fill:#FCE4EC,stroke:#AD1457,stroke-width:3px,color:#880E4F
    style External fill:#FFF3E0,stroke:#E65100,stroke-width:3px,color:#BF360C
    style LoaderService fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style DB fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1
    style API fill:#E0F2F1,stroke:#00838F,stroke-width:2px,color:#006064
    style AdminUI fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px,color:#4A148C
    style StoreApp fill:#FCE4EC,stroke:#AD1457,stroke-width:2px,color:#880E4F
```
