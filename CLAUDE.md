# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a **documentation-only repository**. It contains no application source code, build system, package manager, or tests. All content is Markdown files with embedded **Mermaid** diagrams that document the architecture of a **retail Pricebook Distribution System** (the system itself lives in other repositories / is not present here).

Because there is no build/lint/test toolchain, "working in this repo" means editing Markdown and Mermaid. The main quality concern is that Mermaid blocks render correctly (validate syntax at https://mermaid.live or with a Mermaid renderer before committing).

## The System Being Documented

A three-tier pipeline that distributes pricing/promotion data from a central source to in-store POS systems:

1. **Central Loader Service** (.NET Worker) — scans an incoming folder, validates/parses dropped pricebook files (SHA-256 dedupe), loads rows into SQL Server inside a transaction, and archives originals.
2. **SQL Server** — 6 tables: `pricebook_file` → `pricebook_batch` → (`pricebook_item`, `pricebook_promotion`), plus `store_pricebook_status` and `store_pricebook_event_log`. See `05-database-erd.md` for the authoritative schema.
3. **Store Update API** (ASP.NET Core) — three endpoints: check latest batch, download batch, post status.
4. **Store-Side App** (.NET Worker) — polls the API, downloads approved batches, generates **NAXML** files, places them in the POS import folder, and reports status back.
5. **Admin Interface** — reviews files/batches, approves & publishes batches, and reviews errors.

Data flows: generation process → drop folder → Loader → DB → (admin approval/publish) → API → store app → NAXML → POS.

## File Organization

Files are numbered to impose a deliberate reading order; keep this convention when adding documents. Each file is single-topic:

- `01-system-overview.md` — end-to-end flowchart spanning all tiers
- `02-file-intake-flow.md` — central intake flowchart + file status state machine
- `03-batch-publishing-flow.md` — approval/publishing flowchart + batch status state machine
- `04-store-update-flow.md` — store polling/download/NAXML flowchart + store-event state machine
- `05-database-erd.md` — full ER diagram (schema source of truth)
- `06-api-sequence.md` — API request/response sequence diagram
- `07-admin-ui-navigation.md` — admin UI navigation map
- `08-admin-ui-user-flows.md` — admin user task flows

## Editing Conventions (follow these to stay consistent)

- **Pair flowcharts with state machines.** Process docs (`02`–`04`) contain both a `flowchart` and a `stateDiagram-v2` for the relevant status lifecycle. New process docs should follow the same pairing.
- **High-contrast styling is intentional.** Diagrams use a shared `classDef` palette with white text on solid fills and `font-size:18px` for legibility (the most recent commit was a dedicated readability pass — do not regress it). Conventional color roles: external=orange (`#E65100`), storage=slate (`#455A64`), process=green (`#2E7D32`), db=blue (`#1565C0`), api=teal (`#00838F`), admin=purple (`#6A1B9A`), store=pink (`#AD1457`). Reuse these when extending diagrams.
- **Status vocabularies are shared across diagrams and must stay aligned** with the `status` columns in `05-database-erd.md`:
  - File: `Received → Loading → Loaded → Archived`, with `Skipped` (duplicate), `Failed`, `Superseded`.
  - Batch: `Pending → Approved → Published`, with `Rejected`, `Superseded`.
  - Store event: `Checked → Downloaded → Generated → ImportFolderUpdated`, with `Skipped`, `Failed`.
  Changing a status name in one diagram means updating it everywhere it appears.

## Claude Code Command Suite

`.claude/commands/` defines a custom **"core PIV loop"** (Prime → Plan → Implement → Validate) workflow plus validation commands. Key skills: `core_piv_loop:prime` (load context), `core_piv_loop:plan-feature`, `core_piv_loop:execute`, and the `validation:*` set (code-review, validate, system-review, execution-report). These are workflow tooling, not part of the documented pricebook system.
