---
id: nes-fed1
status: open
deps: []
links: []
created: 2026-01-20T22:27:44Z
type: feature
priority: 1
assignee: Borjan Tchakaloff
---
# Strip git-redundant metadata from YAML frontmatter

Lean into git to remove metadata already tracked in commit history, reducing duplication and adhering to Unix philosophy of single source of truth.

## Design

Current redundancy: id/created/assignee duplicate git data. Keep only business logic fields: status, type, priority, deps, links. Derive metadata from git log at read time.

## Acceptance Criteria

YAML contains only business fields. tk show derives created/author from git. All tests pass. Migration strategy documented.

