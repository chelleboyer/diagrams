# Database Entity Relationship Diagram

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Segoe UI, Helvetica, Arial, sans-serif","fontSize":"14px","primaryColor":"#E3F2FD","primaryTextColor":"#0D47A1","primaryBorderColor":"#1565C0","lineColor":"#37474F","textColor":"#212121","attributeBackgroundColorOdd":"#ECEFF1","attributeBackgroundColorEven":"#FFFFFF"}}}%%
erDiagram
    pricebook_file ||--o{ pricebook_batch : "creates"
    pricebook_batch ||--o{ pricebook_item : "contains"
    pricebook_batch ||--o{ pricebook_promotion : "contains"
    pricebook_batch ||--o{ store_pricebook_status : "referenced by"
    pricebook_batch ||--o{ store_pricebook_event_log : "referenced by"

    pricebook_file {
        int id PK
        nvarchar file_name
        nvarchar source_path
        nvarchar archive_path
        nvarchar file_hash UK
        date business_date
        date effective_date
        nvarchar status
        datetime2 loaded_at
        datetime2 created_at
        nvarchar error_message
    }

    pricebook_batch {
        int id PK
        int pricebook_file_id FK
        nvarchar batch_number
        date effective_date
        nvarchar status
        datetime2 approved_at
        nvarchar approved_by
        datetime2 published_at
        nvarchar published_by
        datetime2 created_at
    }

    pricebook_item {
        bigint id PK
        int pricebook_batch_id FK
        nvarchar store_number
        nvarchar upc
        nvarchar item_number
        nvarchar description
        nvarchar department
        nvarchar category
        decimal retail_price
        decimal cost
        nvarchar tax_group
        bit is_active
        date effective_date
        datetime2 created_at
    }

    pricebook_promotion {
        bigint id PK
        int pricebook_batch_id FK
        nvarchar store_number
        nvarchar promo_id
        nvarchar promo_type
        nvarchar description
        date start_date
        date end_date
        nvarchar item_upc
        decimal discount_amount
        decimal discount_percent
        datetime2 created_at
    }

    store_pricebook_status {
        bigint id PK
        nvarchar store_number
        int last_downloaded_batch_id FK
        datetime2 last_downloaded_at
        datetime2 last_generated_naxml_at
        nvarchar last_import_status
        nvarchar last_error_message
        datetime2 updated_at
    }

    store_pricebook_event_log {
        bigint id PK
        nvarchar store_number
        int pricebook_batch_id FK
        nvarchar event_type
        nvarchar status
        nvarchar message
        datetime2 created_at
    }
```
