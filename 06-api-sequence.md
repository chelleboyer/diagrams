# API Interaction — Sequence Diagrams

## Store Checks for Update and Downloads

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Segoe UI, Helvetica, Arial, sans-serif","fontSize":"14px","actorBkg":"#1565C0","actorBorder":"#0D47A1","actorTextColor":"#ffffff","actorLineColor":"#37474F","signalColor":"#212121","signalTextColor":"#212121","noteBkgColor":"#FFF3E0","noteTextColor":"#BF360C","noteBorderColor":"#E65100","sequenceNumberColor":"#ffffff","activationBkgColor":"#BBDEFB","activationBorderColor":"#1565C0"}}}%%
sequenceDiagram
    participant Store as Store-Side App
    participant API as Store Update API
    participant DB as SQL Server

    Note over Store: Scheduled wake-up

    Store->>+API: GET /api/stores/123/pricebook/latest
    API->>+DB: Query latest published batch<br/>for store 123
    DB-->>-API: Batch #456, effective 2026-06-22
    API-->>-Store: { batchId: 456, hasUpdate: true }

    Note over Store: New batch available — download it

    Store->>+API: GET /api/stores/123/pricebook/456/download
    API->>+DB: Query items & promotions<br/>for batch 456, store 123
    DB-->>-API: Items[], Promotions[]
    API-->>-Store: { items: [...], promotions: [...] }

    Note over Store: Generate NAXML files locally

    Store->>Store: Generate NAXML in working folder
    Store->>Store: Validate generated files
    Store->>Store: Move files to POS import folder
    Store->>Store: Archive files locally

    Store->>+API: POST /api/stores/123/pricebook/456/status
    Note right of Store: { status: "ImportFolderUpdated",<br/>message: "NAXML files created" }
    API->>+DB: Update store_pricebook_status<br/>Insert store_pricebook_event_log
    DB-->>-API: OK
    API-->>-Store: 200 OK
```

## Store Encounters Error

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Segoe UI, Helvetica, Arial, sans-serif","fontSize":"14px","actorBkg":"#1565C0","actorBorder":"#0D47A1","actorTextColor":"#ffffff","actorLineColor":"#37474F","signalColor":"#212121","signalTextColor":"#212121","noteBkgColor":"#FFF3E0","noteTextColor":"#BF360C","noteBorderColor":"#E65100","sequenceNumberColor":"#ffffff","activationBkgColor":"#BBDEFB","activationBorderColor":"#1565C0"}}}%%
sequenceDiagram
    participant Store as Store-Side App
    participant API as Store Update API
    participant DB as SQL Server

    Store->>+API: GET /api/stores/123/pricebook/latest
    API-->>-Store: { batchId: 456, hasUpdate: true }

    Store->>+API: GET /api/stores/123/pricebook/456/download
    API-->>-Store: { items: [...] }

    Store->>Store: Attempt NAXML generation
    Note over Store: Generation fails —<br/>missing required field

    Store->>+API: POST /api/stores/123/pricebook/456/status
    Note right of Store: { status: "Failed",<br/>message: "NAXML generation error:<br/>missing tax_group for UPC 012345" }
    API->>+DB: Update status, log error
    DB-->>-API: OK
    API-->>-Store: 200 OK

    Note over Store: Log error locally,<br/>retry next cycle
```

## Admin Publishes a Batch

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Segoe UI, Helvetica, Arial, sans-serif","fontSize":"14px","actorBkg":"#1565C0","actorBorder":"#0D47A1","actorTextColor":"#ffffff","actorLineColor":"#37474F","signalColor":"#212121","signalTextColor":"#212121","noteBkgColor":"#FFF3E0","noteTextColor":"#BF360C","noteBorderColor":"#E65100","sequenceNumberColor":"#ffffff","activationBkgColor":"#BBDEFB","activationBorderColor":"#1565C0"}}}%%
sequenceDiagram
    participant Admin as Admin User
    participant UI as Admin Interface
    participant API as Admin API
    participant DB as SQL Server

    Admin->>+UI: Navigate to Batches View
    UI->>+API: GET /api/admin/batches?status=Pending
    API->>+DB: Query pending batches
    DB-->>-API: Batch list
    API-->>-UI: Batch list
    UI-->>-Admin: Display pending batches

    Admin->>+UI: Click "Approve" on Batch #456
    UI->>+API: POST /api/admin/batches/456/approve
    API->>+DB: Update status = Approved,<br/>approved_by, approved_at
    DB-->>-API: OK
    API-->>-UI: Approved
    UI-->>-Admin: Show updated status

    Admin->>+UI: Click "Publish" on Batch #456
    UI->>+API: POST /api/admin/batches/456/publish
    API->>+DB: Update status = Published,<br/>published_by, published_at
    Note over DB: Mark older batches<br/>for same date as Superseded
    DB-->>-API: OK
    API-->>-UI: Published
    UI-->>-Admin: Show updated status
```
