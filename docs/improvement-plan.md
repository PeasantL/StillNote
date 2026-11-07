# StillNote improvement plan

Prepared 8 November 2026. This is a living implementation plan for the existing
Flask/SQLite app, with an iPad landscape writing workflow as the primary target.

## Evidence and boundaries

- The repository contains a small, dependency-light app with plain text editing,
  tags, pins, archive, search, autosave, and Markdown ZIP export.
- The checkout's `instance/notes.db` contains zero notes. Actual note topics,
  library size, editing cadence, and feature use are unknown. No personal note
  text belongs in this document, fixtures, analytics, or Git history.
- The existing WebKit tests simulate the visual viewport and keyboard. They
  cannot establish native iPad Home Screen/Safari keyboard correctness.
- Code inspection found pending saves can be abandoned when changing notes;
  simultaneous requests can overwrite edits; list refreshes can replace the
  selected note's server state while the editor has newer text; save failures
  do not stop archive/navigation; deleting a note is irreversible.
- Every autosave fetches the whole library and all tags. Lists include complete
  note bodies, and tag serialization performs an extra query per note. Search
  responses have no ordering guard. SQLite connection context managers commit
  transactions but do not themselves close connections.
- Tracking is currently absent. Usage decisions must wait for measured evidence;
  an unused feature may still be valuable insurance (backup, recovery, export).

## Principles

1. Protect writing before adding convenience features.
2. Preserve the calm interface, offline assets, simple deployment, and existing
   landscape VisualViewport behavior. Keep optional controls out of the editor.
3. Keep personal tracking on the user's own server, off by default, explicit,
   inspectable, exportable, clearable, bounded, and independent of saving notes.
4. Measure action counts and coarse performance distributions, never note text,
   titles, tags, search strings, note identifiers, IPs, keystrokes, or fingerprints.
5. Deliver in reviewable commits with meaningful API and browser regressions.
   Avoid framework migrations and speculative performance rewrites.

## Ordered delivery

| Phase | Work and rationale | Acceptance / evidence |
| --- | --- | --- |
| 1 — Writing safety | Serialize saves; bind snapshots to note ID; flush before switching/creating/archiving; retain browser drafts on every edit; retry; recover after reload; revision conflicts across tabs/devices. | Delay/fail PATCH requests while typing/navigating; verify exact saved text, recoverable drafts, visible failure/conflict state, and no silent overwrite. |
| 2 — Efficient library | Bounded note previews, batched tag reads, explicit pagination, server-side pinned filter, stable ordering, guard stale search responses; update saved rows locally rather than reload bodies. Close database connections and acquire write transactions before read/modify/write. | Compare response sizes on realistic synthetic long notes; query-count regression independent of library size; filter/pagination checks and out-of-order browser requests. |
| 3 — Recoverability | Trash/restore with explicit permanent deletion; versioned full-fidelity JSON backup and validated additive restore, preserving Markdown export. | Migration from old schema, trash visibility/isolation, round-trip all metadata, duplicate import detection, invalid backup rollback, no overwrite of existing notes. |
| 4 — Personal usage insights | Settings/insights dialog, explicit opt-in, daily aggregate allowlist, action counters and coarse startup/save/search timing, export/clear/disable; 90-day retention. | Disabled ingestion stores nothing; reject arbitrary fields; verify export contains no note/search data; failure cannot interrupt writing; tracking toggles and dashboard work in WebKit. |
| 5 — Workflow improvements from evidence | Review actual notes read-only and at least 2–4 weeks of use; improve navigation, quick capture, templates, daily notes, sort modes, or editor conveniences according to observed work. | Written problem and before/after task steps for each feature; user confirmation of workflow fit; compare action rates and latency, not raw click maximization. |
| 6 — Scale and resilience | Evaluate SQLite FTS5, cursor pagination/virtualization, scheduled SQLite online backups, revision history, Markdown import/preview, and richer offline editing. | Implement only after measured need; test backup restore and real offline/conflict paths. No service-worker write queue without a conflict policy. |
| 7 — Delivery quality | CI API/WebKit checks, dependency update policy, deployment/restore runbook, native iPad landscape checklist, accessibility/zoom audit. | Repeatable fresh checkout setup; retained keyboard regressions; physical device validation explicitly recorded separately. |

The first implementation batch covers phases 1–4, with documentation and
automated checks from phase 7. Later phases remain evidence-driven work, not
claims of completed functionality.

## Design details and tradeoffs

### Saving and recovery

- A monotonically increasing server revision detects stale writers, including
  writes within the same timestamp second. A conflict returns HTTP 409 without
  modifying the note. Keep local text and let the user reload the saved version
  or preserve their draft as a separate note; never silently choose a winner.
- Local drafts are recovery copies in browser storage, not a complete offline
  library or backup. Store only unsaved edits, remove a copy only when that exact
  edit is acknowledged, and explain storage failure visibly.
- Save on document visibility change as a best effort and warn on leaving with
  unsaved edits. Mobile termination can skip lifecycle callbacks, so persist
  drafts at input time. Local drafts remain personal data on the device.
- Do not remove or reinitialize the textarea after a successful save: preserve
  cursor, scroll position, focus, and text typed during the request.

### Storage and search

- Use additive, repeatable schema migrations. SQLite remains the source of truth.
- Keep existing full-note API compatibility; give the browser a summary mode.
  Limit preview content in SQL, not after transferring whole bodies to Python.
- Search remains literal substring matching initially. FTS token/prefix semantics
  differ; choose them only with a real library and explicit user expectations.
- Deterministic ordering uses pin, update time, and ID. Paginate to avoid
  rendering every note. Index based on query plans, not intuition.

### Backup and deletion

- Ordinary delete moves a note to Trash. Permanent delete requires an explicit
  action in Trash. No automatic note deletion based on analytics or age.
- Full backups include note text, tags, pins, archive/trash state, and dates;
  usage aggregates and browser drafts are separate. Restores are additive and
  atomic, with strict validation before writes and duplicate detection.
- JSON download is a manual snapshot. A later deployment task should schedule
  SQLite online backups and test recovery; do not copy a live WAL database file
  as if it were a complete backup.

### Measurement and review

- Suggested measures: active days; note opens/creates/saves; feature action mix;
  searches with/without matches; save failures/conflicts; startup/save/search
  timing buckets. Counts are per action, not sessions or unique people.
- No third-party analytics, tracking cookies, automatic remote reporting, or
  automatic feature removal. Existing hosting access logs have separate behavior.
- Start with aggregate counters instead of event rows. Prune on collection/read
  and expose retention in the UI. An export supports future analysis with the
  user's permission; it does not send data to an assistant automatically.
- Review 14–28 days later: identify repeated friction, investigate failures,
  benchmark the real library read-only, propose a small change, then compare.
  Rarely used recovery/accessibility actions are exempt from popularity pruning.

## Verification matrix

- API: migrations, malformed payloads, revisions, simultaneous stale saves,
  tags, literal search, pinned/archive/trash filters, paging, summary query count,
  backup validation/round-trip/deduplication, analytics privacy/retention/toggles.
- WebKit: rapid note switch, edits during delayed save, failed save then retry,
  reload draft recovery, two-tab conflict, out-of-order search, trash restoration,
  backup controls, insights, and the existing keyboard/layout tests.
- Native iPad (open): Home Screen and Safari, landscape keyboard open/closed,
  long notes, title/tags, software/hardware/floating keyboard, app backgrounding,
  reconnecting, draft recovery, download/upload flows, zoom and accessibility.
- Release: clean `git diff --check`, complete tests, logical commits, no real
  personal data or generated runtime artifacts tracked. Git push/deployment is
  separate from this local implementation batch.

## Technical references

- [SQLite isolation](https://sqlite.org/isolation.html) and
  [transactions](https://sqlite.org/lang_transaction.html): acquire write intent
  before a read/modify/write operation, with conditional revision checks.
- [Page lifecycle guidance](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)
  and [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API):
  lifecycle saves supplement immediate draft persistence; mobile unload is not
  a reliable recovery mechanism.

## Delivery record

- Planning: repository and local data inspected; baseline tests pending.
- Phases 1–4: pending implementation and verification.
- Personal usage review and native iPad validation: pending access/device use.
