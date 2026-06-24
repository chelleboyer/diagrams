# Admin UI — Navigation Flow & Wireframes

## Site Map / Navigation Structure

```mermaid
flowchart TD
    Login["Login Page"] --> Dashboard

    Dashboard["Dashboard<br/>(Home)"]

    Dashboard --> Files["Pricebook Files"]
    Dashboard --> Batches["Pricebook Batches"]
    Dashboard --> Stores["Store Status"]
    Dashboard --> Errors["Error Review"]

    Files --> FileDetail["File Detail"]
    Batches --> BatchDetail["Batch Detail"]
    Stores --> StoreDetail["Store Detail"]

    BatchDetail -->|"Approve"| BatchDetail
    BatchDetail -->|"Publish"| BatchDetail
    BatchDetail -->|"Reject"| BatchDetail

    StoreDetail --> StoreEventLog["Store Event Log"]

    style Dashboard fill:#2196F3,color:#fff
    style Files fill:#4CAF50,color:#fff
    style Batches fill:#FF9800,color:#fff
    style Stores fill:#9C27B0,color:#fff
    style Errors fill:#f44336,color:#fff

    %% ---- Readable defaults for entry + detail nodes ----
    classDef default fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#212121,font-size:18px;
    classDef entry fill:#455A64,stroke:#263238,stroke-width:2px,color:#ffffff,font-size:18px;
    classDef detail fill:#00838F,stroke:#006064,stroke-width:2px,color:#ffffff,font-size:18px;
    class Login entry;
    class FileDetail,BatchDetail,StoreDetail,StoreEventLog detail;
```

## Navigation Bar (All Pages)

```
+------------------------------------------------------------------+
| [Logo] Pricebook Admin    Files | Batches | Stores | Errors      |
+------------------------------------------------------------------+
```

---

## Screen: Dashboard (Home)

```
+------------------------------------------------------------------+
| PRICEBOOK ADMIN — DASHBOARD                                      |
+------------------------------------------------------------------+
|                                                                   |
|  +-- Summary Cards ----------------------------------------+     |
|  |                                                          |     |
|  |  [  Files Today  ]  [Pending Batches]  [Published Today] |     |
|  |  [      3        ]  [      2        ]  [      1        ] |     |
|  |                                                          |     |
|  |  [Failed Files   ]  [Stores Current ]  [Stores Failed  ] |     |
|  |  [      1        ]  [     42        ]  [      3        ] |     |
|  |                                                          |     |
|  +----------------------------------------------------------+     |
|                                                                   |
|  +-- Recent Activity -----------------------------------+         |
|  | Time       | Event                        | Status   |         |
|  |------------|------------------------------|----------|         |
|  | 10:15 AM   | File pricebook_0622.csv      | Loaded   |         |
|  | 10:16 AM   | Batch #457 created           | Pending  |         |
|  | 09:45 AM   | Store 105 downloaded #456    | OK       |         |
|  | 09:30 AM   | Batch #456 published         | Published|         |
|  | 09:12 AM   | Store 203 NAXML failed       | Failed   |         |
|  +------------------------------------------------------+         |
|                                                                   |
|  +-- Stores Not Checked In (>24h) ----------------------+         |
|  | Store # | Last Check-In     | Last Batch | Status    |         |
|  |---------|-------------------|------------|-----------|         |
|  | 301     | 2026-06-21 08:00  | #450       | Stale     |         |
|  | 415     | 2026-06-20 14:30  | #448       | Stale     |         |
|  +------------------------------------------------------+         |
+------------------------------------------------------------------+
```

---

## Screen: Pricebook Files List

```
+------------------------------------------------------------------+
| PRICEBOOK FILES                                 [Refresh]         |
+------------------------------------------------------------------+
| Filter: [All Statuses v]  Date: [________] to [________] [Apply] |
+------------------------------------------------------------------+
| File Name             | Eff. Date  | Status   | Loaded At  | Err |
|-----------------------|------------|----------|------------|-----|
| pricebook_0622.csv    | 2026-06-22 | Archived | 10:15 AM   |     |
| pricebook_0621.csv    | 2026-06-21 | Archived | Jun 21     |     |
| pricebook_0620_v2.csv | 2026-06-20 | Failed   | Jun 20     | [!] |
| pricebook_0620.csv    | 2026-06-20 | Archived | Jun 20     |     |
+------------------------------------------------------------------+
| Showing 1-4 of 4                          [< Prev]  [Next >]     |
+------------------------------------------------------------------+

Click row -> File Detail
Click [!] -> Error detail popover
```

---

## Screen: File Detail

```
+------------------------------------------------------------------+
| < Back to Files                                                   |
+------------------------------------------------------------------+
| FILE: pricebook_0620_v2.csv                                      |
+------------------------------------------------------------------+
| Source Path:    \\server\pricebooks\incoming\pricebook_0620_v2.csv|
| Archive Path:  \\server\pricebooks\archive\failed\...            |
| File Hash:     a1b2c3d4e5...                                     |
| Business Date: 2026-06-20                                        |
| Effective Date:2026-06-20                                        |
| Status:        FAILED                                            |
| Loaded At:     2026-06-20 09:30:15 UTC                           |
| Created At:    2026-06-20 09:30:00 UTC                           |
+------------------------------------------------------------------+
| ERROR                                                             |
| Row 1523: Missing required field 'upc' — column was empty.       |
| Row 1524: Invalid retail_price value 'N/A' — expected decimal.   |
+------------------------------------------------------------------+
| LINKED BATCH: None (load failed)                                  |
+------------------------------------------------------------------+
```

---

## Screen: Pricebook Batches List

```
+------------------------------------------------------------------+
| PRICEBOOK BATCHES                               [Refresh]         |
+------------------------------------------------------------------+
| Filter: [All Statuses v]  Date: [________] to [________] [Apply] |
+------------------------------------------------------------------+
| Batch # | Source File          | Eff. Date  | Status    | Action |
|---------|----------------------|------------|-----------|--------|
| 457     | pricebook_0622.csv   | 2026-06-22 | Pending   |[Approve|Reject]|
| 456     | pricebook_0621.csv   | 2026-06-21 | Published | —      |
| 455     | pricebook_0620.csv   | 2026-06-20 | Superseded| —      |
| 454     | pricebook_0619.csv   | 2026-06-19 | Rejected  | —      |
+------------------------------------------------------------------+
| Showing 1-4 of 4                          [< Prev]  [Next >]     |
+------------------------------------------------------------------+

Click row -> Batch Detail
```

---

## Screen: Batch Detail

```
+------------------------------------------------------------------+
| < Back to Batches                                                 |
+------------------------------------------------------------------+
| BATCH #457                                                        |
+------------------------------------------------------------------+
| Source File:    pricebook_0622.csv                                |
| Effective Date: 2026-06-22                                       |
| Status:         PENDING                                          |
| Created At:     2026-06-22 10:16:00 UTC                          |
| Approved By:    —                                                |
| Published By:   —                                                |
+------------------------------------------------------------------+
| ACTIONS                                                           |
| [  Approve  ]   [  Reject  ]                                     |
|                                                                   |
| (After approval:)                                                |
| [  Publish  ]                                                     |
+------------------------------------------------------------------+
| ITEMS SUMMARY                                                     |
| Total Items:     4,812                                           |
| Stores Covered:  47                                              |
| Departments:     12                                              |
+------------------------------------------------------------------+
| ITEM PREVIEW                                                      |
| Store | UPC           | Description        | Retail | Dept      |
|-------|---------------|--------------------|--------|-----------|
| 101   | 012345678901  | Coca-Cola 20oz     | $2.19  | Beverages |
| 101   | 012345678902  | Pepsi 20oz         | $2.19  | Beverages |
| 101   | 098765432101  | Marlboro Red Kings | $9.49  | Tobacco   |
| ...   | ...           | ...                | ...    | ...       |
+------------------------------------------------------------------+
| Showing 1-3 of 4,812                      [< Prev]  [Next >]     |
+------------------------------------------------------------------+
```

---

## Screen: Store Status List

```
+------------------------------------------------------------------+
| STORE STATUS                                    [Refresh]         |
+------------------------------------------------------------------+
| Filter: [All v]  Show: [Stale Only] [Failed Only]                |
+------------------------------------------------------------------+
| Store # | Last Batch | Downloaded At     | NAXML Gen'd   | Status|
|---------|------------|-------------------|---------------|-------|
| 101     | #456       | Jun 21 09:45      | Jun 21 09:46  |  OK   |
| 102     | #456       | Jun 21 10:00      | Jun 21 10:01  |  OK   |
| 203     | #456       | Jun 21 10:15      | —             | FAIL  |
| 301     | #450       | Jun 19 08:00      | Jun 19 08:01  | STALE |
| 415     | #448       | Jun 18 14:30      | Jun 18 14:31  | STALE |
+------------------------------------------------------------------+
| Showing 1-5 of 47                         [< Prev]  [Next >]     |
+------------------------------------------------------------------+

Status badges:
  OK    = current batch, NAXML generated
  FAIL  = last attempt failed
  STALE = hasn't checked in >24h or behind by 2+ batches

Click row -> Store Detail
```

---

## Screen: Store Detail

```
+------------------------------------------------------------------+
| < Back to Store Status                                            |
+------------------------------------------------------------------+
| STORE #203                                                        |
+------------------------------------------------------------------+
| Last Downloaded Batch:    #456                                   |
| Last Downloaded At:       2026-06-21 10:15:00 UTC                |
| Last NAXML Generated At:  —                                      |
| Last Import Status:       Failed                                 |
| Last Error:               NAXML generation error: missing        |
|                           tax_group for UPC 012345678901         |
+------------------------------------------------------------------+
| EVENT LOG                                                         |
| Time                | Batch | Event          | Status  | Message |
|---------------------|-------|----------------|---------|---------|
| Jun 21 10:15        | #456  | Download       | OK      |         |
| Jun 21 10:16        | #456  | NAXML Generate | Failed  | miss... |
| Jun 21 09:00        | #456  | Check          | OK      | Update  |
| Jun 20 10:00        | #455  | Download       | OK      |         |
| Jun 20 10:01        | #455  | NAXML Generate | OK      |         |
| Jun 20 10:01        | #455  | Import Folder  | OK      |         |
+------------------------------------------------------------------+
| Showing 1-6 of 24                         [< Prev]  [Next >]     |
+------------------------------------------------------------------+
```

---

## Screen: Error Review

```
+------------------------------------------------------------------+
| ERROR REVIEW                                    [Refresh]         |
+------------------------------------------------------------------+
| Tab: [File Errors] [Store Errors] [Stale Stores]                 |
+------------------------------------------------------------------+

--- File Errors Tab ---
| File Name             | Date       | Error                       |
|-----------------------|------------|-----------------------------|
| pricebook_0620_v2.csv | 2026-06-20 | Row 1523: Missing 'upc'    |
+------------------------------------------------------------------+

--- Store Errors Tab ---
| Store # | Batch | Date            | Error                       |
|---------|-------|-----------------|-----------------------------|
| 203     | #456  | Jun 21 10:16    | NAXML gen: missing tax_group|
| 301     | #452  | Jun 20 09:00    | API timeout on download     |
+------------------------------------------------------------------+

--- Stale Stores Tab ---
| Store # | Last Check-In    | Last Batch | Days Behind |
|---------|------------------|------------|-------------|
| 301     | Jun 19 08:00     | #450       | 3           |
| 415     | Jun 18 14:30     | #448       | 4           |
+------------------------------------------------------------------+
```
