# Batch Approval & Publishing — Data Flow

```mermaid
flowchart TD
    LoadSuccess([File Loaded Successfully]) --> CreateBatch["Create pricebook_batch<br/>Status: Pending"]

    CreateBatch --> AdminReview["Admin Reviews Batch<br/>in Admin Interface"]

    AdminReview --> Decision{Admin Decision}

    Decision -->|Approve| SetApproved["Status: Approved<br/>Record approved_by, approved_at"]
    Decision -->|Reject| SetRejected["Status: Rejected<br/>Record reason"]

    SetApproved --> PublishDecision{Publish Now?}
    PublishDecision -->|Yes| SetPublished["Status: Published<br/>Record published_by, published_at"]
    PublishDecision -->|Later| WaitPublish["Batch Stays Approved<br/>Until Manually Published"]
    WaitPublish -->|Admin publishes| SetPublished

    SetPublished --> CheckSupersede{"Other Published Batches<br/>for Same Effective Date?"}
    CheckSupersede -->|Yes| SupersedeOld["Mark Older Batches:<br/>Superseded"]
    CheckSupersede -->|No| Available

    SupersedeOld --> Available["Batch Available<br/>to Store API"]

    SetRejected --> NotAvailable["Batch NOT Available<br/>to Stores"]

    style LoadSuccess fill:#4CAF50,color:#fff
    style SetPublished fill:#2196F3,color:#fff
    style SetRejected fill:#f44336,color:#fff
    style Available fill:#4CAF50,color:#fff
    style NotAvailable fill:#f44336,color:#fff

    %% ---- Readable defaults for plain process + decision nodes ----
    classDef default fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#212121,font-size:18px;
    classDef decision fill:#FFB300,stroke:#FF6F00,stroke-width:2px,color:#212121,font-size:18px;
    class Decision,PublishDecision,CheckSupersede decision;
```

## Batch Status Transitions

```mermaid
stateDiagram-v2
    [*] --> Pending : Batch created from loaded file
    Pending --> Approved : Admin approves
    Pending --> Rejected : Admin rejects
    Approved --> Published : Admin publishes
    Approved --> Rejected : Admin changes decision
    Published --> Superseded : Newer batch published for same effective date
    Rejected --> [*] : Terminal state (not downloadable)
    Superseded --> [*] : Terminal state (replaced by newer batch)

    classDef ok fill:#2E7D32,stroke:#1B5E20,color:#ffffff,font-size:18px;
    classDef fail fill:#C62828,stroke:#8E0000,color:#ffffff,font-size:18px;
    classDef info fill:#1565C0,stroke:#0D47A1,color:#ffffff,font-size:18px;
    classDef done fill:#546E7A,stroke:#37474F,color:#ffffff,font-size:18px;
    class Approved ok;
    class Published info;
    class Rejected fail;
    class Superseded done;
```
