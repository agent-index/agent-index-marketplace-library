---
name: create-doc
type: task
version: 1.3.0
collection: library
description: Create a document in the library — org-public by default (the /shared/library/ commons) or private (the owner's My Drive, content gated to owner + grants). Files the doc under a chosen group, validates its type against the governed vocabulary, and writes the always-public catalog pointer (enriched metadata for public docs only). Going private surfaces the title-leak warning.
stateful: true
produces_artifacts: false
produces_shared_artifacts: true
dependencies:
  skills: []
  tasks: []
external_dependencies:
  - Remote filesystem access
reads_from: "/shared/library-index/"
writes_to: "/shared/library/, id:{member_folder_id}/library/, /shared/library-index/"
---

## About This Task

Create Document files a new document in the library. A document is a **folder** (`doc.md` + `meta.json` + an `assets/` subfolder for images/attachments), so docs can carry images. The doc is **org-public by default** — living in the `/shared/library/` commons where every member can read and collaboratively edit it — or **private**, living in the owner's My Drive and readable only by the owner and members they later grant.

Two things this task must get right, every time:

1. **The catalog pointer is written in the same operation as the content.** The always-public catalog (`/shared/library-index/`) is the source of truth for what exists; a content write whose pointer write fails must be surfaced and retried, never left silently un-indexed.
2. **Enriched metadata (type, tags, summary) goes in the pointer only for PUBLIC docs.** A private doc's pointer carries title + placement + owner + lifecycle dates **only** — never a summary, tags, or anything content-derived (decision 6). And a private doc's **title is still org-public** — so creating private triggers the title-leak warning (decision 5).

### Inputs
Group placement, title, body (and any images), doc type, and the visibility choice.

### Outputs
- Public: `{library_path}/{group-path}/{doc-slug}/` (`doc.md`, `meta.json`, `assets/`) + a catalog pointer with enriched fields.
- Private: `id:{member_folder_id}/library/{doc-slug}/` (same layout) + a catalog pointer **without** enriched fields.

---

## Configuration

Read from `collection-setup-responses.md`:

- **`library_path`** (default `/shared/library/`), **`library_index_path`** (default `/shared/library-index/`)
- **`library_default_visibility`** — `org_public_first` | `ask` | `private_first`
- **`library_default_review_cadence_days`** (default `180`)
- **`doc_type_policy`** (`locked` | `open`) and **`doc_types`** (the vocabulary)

---

## Workflow

### Step 0 — Adapter check
**Adapter check (core 4.3.0).** Read the local `mcp-servers/filesystem/adapter.json` (`name`, `version`). Compare versions numerically, one component at a time (2.9.0 is below 2.12.0; 2.10.0 is not below 2.8.0). If `name` is `agent-index-filesystem-gdrive` and `version` is below 2.12.0, or `agent-index-filesystem-onedrive` and below 2.8.0, or the file can't be read, stop before reading anything from the org and say: "This needs a newer filesystem adapter than this computer has ({version}, or "unknown"). Say `@ai:update` to install the one your org has published." This task names org locations by plain path, which older adapters can't resolve for every member.

### Step 1 — Load configuration and identity
Read setup responses for the parameters above. Read local `member-index.json` for `member_hash` and **`member_folder_id`**. If `member_folder_id` is missing/null, the member's **private My Drive space** (`Agent-Index-Private`) hasn't been provisioned — a private doc lives in the member's OWN My Drive (`id:{member_folder_id}/library/...`), so halt with: **"Your private member space isn't set up yet — run `@ai:member-bootstrap` to provision it (it creates the `Agent-Index-Private` folder in your own My Drive), then retry."** Do NOT tell the member to run `@ai:update` (updates can't create a My Drive folder) and do NOT create it in the shared drive or a hashed folder — the private space is the member's My Drive only (`memberprivspacenotprovisioned`). Verify auth.

### Step 2 — Placement
Ask which group the doc belongs under (read `tree.json`; resolve by name/path; offer `create-group` if the target doesn't exist yet). Record the `group_id`.

### Step 3 — Title and body
Collect the title and the document body (markdown). If the member has images to include, collect them for the `assets/` folder and reference them from `doc.md` with relative paths.

### Step 4 — Doc type (governed vocabulary)
Ask for the doc type, presenting the configured `doc_types`. Validate against `doc-types.json`:
- Value in the list → accept.
- Value **not** in the list and `policy: "open"` → confirm, then append it to `doc-types.json` (transactional) and use it.
- Value **not** in the list and `policy: "locked"` → reject: "‘{type}’ isn't an approved doc type. Current types: {list}. Ask an admin to add it (`@ai:manage-doc-types`), or pick one of these." Re-prompt.
Remind, if the member offers a domain like "IT" or "Server Ops", that those are better as groups in the tree.

### Step 5 — Visibility (with the title-leak gate)
**Duplicate-title check first (finding 88).** Scan the pointers in `{library_index_path}` for this `group_id` (every pointer, public or private, is visible to the caller — pointers are always org-public; skip `status: "archived"` / `"deleted"` ones) and compare titles case-insensitively, ignoring leading/trailing whitespace. If one matches, warn before going on:
  > "There's already a doc titled `{existing title}` in `{group path}` ({public, or private — owned by {owner}}). Create another one with the same title, or give this one a distinct title?"
Rename if the member chooses; otherwise continue. This is a warning, never a block. A rename made here, or at the title-leak notice below, is re-checked once.

Offer the visibility choice per `library_default_visibility`.
- **Public** (default under `org_public_first`): proceed to Step 6 public path.
- **Private**: **render the blocking title-leak notice before writing anything**:
  > "The contents will be private to you and anyone you grant, but the **title `{title}` stays visible to the whole org** in the library tree. If the title itself is sensitive, give this doc a codename or a less-revealing title now."
  Offer to rename on the spot. Only after the member acknowledges/renames, proceed to Step 6 private path.

### Step 6 — Write content + meta.json
Build `meta.json` (and the matching pointer fields):
```json
{
  "id": "doc_{random}", "title": "{title}", "group_id": "{group_id}",
  "owner": "{email}", "owner_hash": "{member_hash}", "scope": "{org_public|private}",
  "type": "{type}", "tags": [...], "summary": "{1-2 sentence summary}",
  "created": "{ISO}", "updated": "{ISO}",
  "last_reviewed": "{ISO=created}", "review_cadence_days": {default}, "review_due": "{created+cadence}",
  "owner_departed": false
}
```
- **Public** → write `doc.md`, `assets/*`, and `meta.json` under `{library_path}/{group-path}/{doc-slug}/`. (For a public doc, `summary`/`tags`/`type` ARE part of `meta.json`.)
- **Private** → write the same folder under `id:{member_folder_id}/library/{doc-slug}/`. The private home is private by default (no grants needed at creation).

### Step 7 — Write the catalog pointer (same operation)
Write the pointer at `{library_index_path}/{id}-{doc-slug}.json` — **keyed on the doc's stable intrinsic `id`, never on `owner_hash`** (bug `libownerxfer`). The `id` never changes when ownership, visibility, or location changes, so every later pointer update is an **in-place content rewrite at the same filename** — never a create-new-plus-delete-old rename. This matters because Shared-Drive *contributors* (members) cannot trash index files, so an owner-keyed filename forces a rename that strands an **undeletable duplicate pointer** on any ownership transfer. Keep `owner`/`owner_hash` as *fields* inside the pointer, not in the filename.
- **Public** → full pointer **with** enriched fields (`type`, `tags`, `summary`) + `location` = the commons path, **plus `folder_id`** = the commons doc folder's Drive id (`aifs_stat` after writing). `folder_id` is still written for older library readers; readers open a public doc by its `location` path on every backend.
- **Private** → pointer **without** `type`/`tags`/`summary`; include `id`, `title`, `group_id`, `owner`, `owner_hash`, `scope: "private"`, lifecycle dates, and `folder_id` **plus `item_drive_id`** — `aifs_stat` the doc folder once and record both its `id` (→ `folder_id`) and `drive_id` (→ `item_drive_id`, adapter 2.3.0+) — instead of a `/shared` path. `item_drive_id` lets a future grantee open the doc cross-drive (C.1.3 `crossdriveread`); it costs nothing now and avoids a re-stat at share time.
JSON-parse-verify after writing. If the pointer write fails after the content write, surface loudly and retry — do not leave the doc un-indexed.

### Step 8 — Confirm
Public: "Created `{title}` ({type}) under `{group path}` — it's org-public; anyone can read it and it'll show up in '@ai:find-doc'." Private: "Created `{title}` privately in your space. Its title shows in the tree; the contents are visible only to you until you share it with '@ai:set-doc-visibility'."

---

## Directives

- The catalog pointer and the content are one logical write — never index without content or write content without indexing.
- **Pointers are keyed on the doc's stable `id` (`{id}-{doc-slug}.json`), and are always LOCATED by scanning the index and matching `id`/`folder_id` — never by reconstructing an owner-derived filename.** Any capability that updates a pointer (visibility, ownership, rename, move, archive) rewrites the existing file **in place**; it must never create a second pointer for the same doc `id`. Legacy pointers named `{owner_hash}-{doc-slug}.json` are read normally by content; `find-doc`/`review-report` reconcile collapses any duplicate `id` (bug `libownerxfer`).
- Enriched metadata (`type`, `tags`, `summary`) is written to the pointer **iff** the doc is org-public. Never put it in a private doc's pointer.
- Always render the title-leak warning before creating a private doc; offer the codename rename.
- A doc folder always contains `doc.md` and `meta.json`; images go in `assets/`.
- Validate `type` against `doc-types.json` per policy; in `open` mode the new type is registered org-wide.
- Use `aifs_*` for all remote operations; never native Read/Write. JSON-parse-verify every catalog write.

---

## Error Handling

- Auth/connectivity failure → halt with `@ai:member-bootstrap`; preserve the collected doc for retry.
- Permission error writing to `{library_path}` (NOT auth) → "You don't appear to have write access to the library commons — ask your admin to run `@ai:install-collection library` to provision member write access." Preserve and retry.
- Member abandons mid-interview → write nothing.
- Pointer write fails after content write → surface the inconsistency explicitly and retry the pointer write; if it can't be completed, tell the member the doc exists but isn't yet discoverable and how to retry.
