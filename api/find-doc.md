---
name: find-doc
type: skill
version: 1.5.0
collection: library
description: The primary read path. Query the catalog (title, tags, summary, type) for docs on a topic, then open only the matching docs the member is allowed to read and summarize them. Private docs the member can't read surface title-only with a request-access affordance.
stateful: false
dependencies:
  skills: []
  tasks: []
external_dependencies:
  - Remote filesystem access
reads_from: "/shared/library-index/, /shared/library/, id:{member_folder_id}/library/"
writes_to: null
---

## About This Skill

Find Document is the **primary read path**. It answers "what do we have on X" / "how do I Y" by querying the catalog's metadata (title, tags, summary, type — enriched fields exist for public docs; private docs match on title only), ranking the candidates, then opening **only** the matching docs the member is allowed to read and summarizing them. It never opens docs the member can't read; those surface title-only with a request-access affordance.

This metadata-first approach is what lets the library scale past a few hundred docs — Claude routes to 2–3 candidates instead of reading everything.

---

## Configuration
`library_index_path` (from setup responses).

---

## Workflow

### Step 0 — Adapter check
**Adapter check (core 4.3.0).** Read the local `mcp-servers/filesystem/adapter.json` (`name`, `version`). Compare versions numerically, one component at a time (2.9.0 is below 2.12.0; 2.10.0 is not below 2.8.0). If `name` is `agent-index-filesystem-gdrive` and `version` is below 2.12.0, or `agent-index-filesystem-onedrive` and below 2.8.0, or the file can't be read, stop before reading anything from the org and say: "This needs a newer filesystem adapter than this computer has ({version}, or "unknown"). Say `@ai:update` to install the one your org has published." This task names org locations by plain path, which older adapters can't resolve for every member.

### Step 1 — Load
Read setup responses; verify auth. Read `tree.json` and the per-doc pointers.

**Collapse duplicate pointers by doc `id` (`libownerxfer`).** Index pointers by their `id` field, not by filename. If two or more pointers share the same `id` — a legacy artifact of the old `{owner_hash}-{slug}` naming, where an ownership change created a second file the member couldn't delete — treat them as ONE doc: keep the entry whose `owner`/`scope` matches the actual ACL (Step 3 reconcile) and suppress the stale twin, noting "`{title}` has a duplicate catalog pointer — an admin should remove the stale one (`@ai:review-report` lists it)." Never present the same doc twice.

### Step 2 — Match
Score pointers against the member's query over `title`, `tags`, `summary`, and `type` (public docs) and `title` (private docs). Rank; keep the top few candidates.

### Step 3 — Open only what's readable
For each top candidate, resolve the read target from its pointer:
- **`org_public`** → read `{location}/doc.md`, the commons `location` path, by plain path on every backend. (The pointer's `folder_id` is still written for older library readers; don't read by it.)
- **`private`/`private_shared`** → the doc lives in the **owner's** personal drive. Open it at the address the pointer gives: on OneDrive the qualified `id:{item_drive_id}:{folder_id}/doc.md` when `item_drive_id` is non-null (C.1.3 `crossdriveread`), else the bare `id:{folder_id}/doc.md` (an older pointer that predates `item_drive_id`); on Google Drive always the bare `id:{folder_id}/doc.md` (the adapter has no qualified form). On OneDrive a bare anchor for a doc on another member's drive resolves against *this* member's drive and returns `PATH_NOT_FOUND` even when the grant exists, which is why the qualified form is used there (the fix for "discoverable but unopenable"). <!-- check22-allow:pointer-fallback -->

Attempt the read; structural privacy means a genuinely ungranted private doc still returns `PATH_NOT_FOUND` (treat as not-readable — Step 4). Do not open more docs than needed to answer. If a private doc 404s *despite* a present grant and the address above (on OneDrive, the `item_drive_id`-qualified anchor), that's a cross-drive bug to surface — **do not** fall back to an external connector to fetch it (CLAUDE.md § "Reads go through aifs only").

**Reconcile the pointer against the actual ACL (`libptrstale`).** A pointer's `owner`/`scope` can drift from reality when a doc's ownership or sharing changed **outside the library** — a raw `transferOwnership`, an out-of-band unshare, or an `owner_departed` offboarding. For each **non-public** candidate you open (or attempt) — skip `scope: org_public`, whose `folder_id` (library 1.7.1+) points at the commons and has the org's ACL — do a best-effort `aifs_get_permissions` on its `folder_id` and compare to the pointer: if the grant set no longer matches the pointer's `scope` (e.g. `private_shared` but only the owner still has access, or `private` but others do), **trust the ACL, not the pointer** — surface the corrected scope and note that "the catalog entry for `{title}` is stale (owner/scope changed outside the library)." **Run this reconcile only when the caller is the pointer's `owner`** (`owner_hash` = the caller's `member_hash`) (finding 71). A grantee's `aifs_get_permissions` doesn't show the full grant set — on OneDrive it lists only the owner — so from a grantee's view every `private_shared` doc would look stale. For a non-owner, a successful read of the doc is the proof of access: the pointer isn't stale, and no ACL check is made. **Flag only — never rewrite the pointer** (this skill writes nothing): report the drift and suggest the fix — the doc's owner can correct it (`@ai:set-doc-visibility` for scope, `@ai:transfer-doc-ownership` for owner), or an admin can catch it with `@ai:review-report`'s stale sweep. Never present a stale pointer's `scope` as fact once the ACL disagrees.

> **Owner-awareness (`getpermsownerwriter`).** On gdrive adapter **2.11.1+**, `aifs_get_permissions` reports the owner of a **My-Drive** item with role `owner`, so a definitive owner check reads that role. On older adapters the owner shows up as `writer` and there is no literal `owner` role, so an absent `owner` role is **expected**, not evidence of ownership drift: **trust the pointer's `owner`** and suggest `@ai:update` if a definitive owner is genuinely needed. Shared-Drive items never carry an `owner` role (the drive owns them). Continue to reconcile genuine `scope`/visibility drift as above.

### Step 4 — Answer
Summarize the relevant doc(s), cite each by title and group path, and link/point to them. If a strong title match is a private doc the member **can't** read, say so: "There's a private doc titled `{title}` owned by {owner} that looks relevant — you can ask for access with `@ai:request-access`." Never guess its contents.

### Step 5 — Offer next steps
Offer to open a specific doc in full, browse the surrounding group, or request access to a gated match.

---

## Directives

- Metadata-first: route via the catalog; open the minimum set of bodies needed.
- Only read docs the member is authorized to read; never bypass privacy.
- Private, unreadable matches → title-only + request-access; never fabricate or infer content.
- Cite docs by title + group path; prefer the org-public canonical doc when several match.
- Use `aifs_*` reads only; this skill writes nothing.

---

## Error Handling

- Auth/connectivity → halt + `@ai:member-bootstrap`.
- A candidate read returns PATH_NOT_FOUND (private, ungranted) → treat as not-readable; surface title-only; continue with other candidates.
- No matches → say so plainly and offer `@ai:browse-library` to explore the taxonomy.
