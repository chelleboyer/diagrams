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
```
