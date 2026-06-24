# Admin UI — User Flow Diagrams

## Flow 1: Admin Reviews and Publishes a New Pricebook

```mermaid
flowchart TD
    Start([Admin Logs In]) --> Dashboard["Dashboard"]
    Dashboard -->|"Sees '2 Pending Batches'"| ClickBatches["Click 'Batches' in Nav"]
    ClickBatches --> BatchList["Batches List<br/>(filtered to Pending)"]
    BatchList -->|"Click Batch #457"| BatchDetail["Batch Detail<br/>#457 — Pending"]

    BatchDetail --> ReviewItems["Review Item Preview<br/>Spot-check prices, counts"]
    ReviewItems --> Approve{Approve or Reject?}

    Approve -->|"Click Approve"| ConfirmApprove["Confirm Dialog:<br/>'Approve Batch #457?'"]
    ConfirmApprove -->|Yes| Approved["Batch Detail<br/>#457 — Approved"]
    Approved -->|"Click Publish"| ConfirmPublish["Confirm Dialog:<br/>'Publish to all stores?'"]
    ConfirmPublish -->|Yes| Published["Batch Detail<br/>#457 — Published"]
    Published --> VerifyStores["Navigate to Store Status<br/>to monitor rollout"]

    Approve -->|"Click Reject"| ConfirmReject["Confirm Dialog:<br/>'Reject Batch #457?'<br/>[Reason: ________]"]
    ConfirmReject -->|Yes| Rejected["Batch Detail<br/>#457 — Rejected"]

    style Start fill:#2196F3,color:#fff
    style Published fill:#4CAF50,color:#fff
    style Rejected fill:#f44336,color:#fff

    classDef default fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#212121,font-size:18px;
    classDef decision fill:#FFB300,stroke:#FF6F00,stroke-width:2px,color:#212121,font-size:18px;
    class Approve decision;
```

## Flow 2: Admin Investigates a Failed Store

```mermaid
flowchart TD
    Start([Admin Logs In]) --> Dashboard["Dashboard"]
    Dashboard -->|"Sees 'Stores Failed: 3'"| ClickStores["Click 'Stores' in Nav"]
    ClickStores --> StoreList["Store Status List"]
    StoreList -->|"Click 'Failed Only' filter"| FilteredList["Filtered: Failed Stores"]
    FilteredList -->|"Click Store #203"| StoreDetail["Store #203 Detail"]

    StoreDetail --> ReadError["Read Last Error:<br/>'missing tax_group for UPC...'"]
    ReadError --> Decision{Action?}

    Decision -->|"Data issue in file"| GoToBatch["Navigate to Batch #456<br/>Review item data"]
    GoToBatch --> FixSource["Fix source data,<br/>re-upload corrected file"]

    Decision -->|"Store config issue"| ContactStore["Contact store IT<br/>to fix local config"]

    Decision -->|"Transient error"| WaitRetry["Wait for next<br/>store check-in cycle"]

    style Start fill:#2196F3,color:#fff
    style ReadError fill:#f44336,color:#fff

    classDef default fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#212121,font-size:18px;
    classDef decision fill:#FFB300,stroke:#FF6F00,stroke-width:2px,color:#212121,font-size:18px;
    class Decision decision;
```

## Flow 3: Admin Investigates a Failed File Load

```mermaid
flowchart TD
    Start([Admin Logs In]) --> Dashboard["Dashboard"]
    Dashboard -->|"Sees 'Failed Files: 1'"| ClickErrors["Click 'Errors' in Nav"]
    ClickErrors --> ErrorReview["Error Review<br/>(File Errors Tab)"]
    ErrorReview -->|"Click failed file row"| FileDetail["File Detail:<br/>pricebook_0620_v2.csv"]

    FileDetail --> ReadError["Read Error Details:<br/>Row 1523: Missing 'upc'<br/>Row 1524: Invalid retail_price"]
    ReadError --> Decision{Root Cause?}

    Decision -->|"Bad source data"| NotifySource["Notify pricebook<br/>generation team"]
    NotifySource --> WaitNewFile["Wait for corrected<br/>file to be re-generated"]

    Decision -->|"File format changed"| UpdateParser["Update loader<br/>parser configuration"]
    UpdateParser --> ReprocessFile["Re-drop file<br/>in incoming folder"]

    style Start fill:#2196F3,color:#fff
    style ReadError fill:#f44336,color:#fff

    classDef default fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#212121,font-size:18px;
    classDef decision fill:#FFB300,stroke:#FF6F00,stroke-width:2px,color:#212121,font-size:18px;
    class Decision decision;
```

## Flow 4: Admin Monitors Daily Rollout

```mermaid
flowchart TD
    Start([Admin Logs In]) --> Dashboard["Dashboard"]

    Dashboard --> CheckCards["Review Summary Cards"]
    CheckCards --> AllGood{"All Stores Current?<br/>No Failed?"}

    AllGood -->|Yes| Done([No Action Needed])

    AllGood -->|No, some stale| ClickStores["Click 'Stores' in Nav"]
    ClickStores --> FilterStale["Filter: Stale Only"]
    FilterStale --> ReviewStale["Review stores not<br/>checked in >24h"]
    ReviewStale --> Escalate["Escalate to store IT<br/>or network team"]

    AllGood -->|No, some failed| ClickErrors["Click 'Errors' in Nav"]
    ClickErrors --> StoreErrors["Store Errors Tab"]
    StoreErrors --> Investigate["Investigate each<br/>failed store"]

    style Start fill:#2196F3,color:#fff
    style Done fill:#4CAF50,color:#fff

    classDef default fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#212121,font-size:18px;
    classDef decision fill:#FFB300,stroke:#FF6F00,stroke-width:2px,color:#212121,font-size:18px;
    class AllGood decision;
```
