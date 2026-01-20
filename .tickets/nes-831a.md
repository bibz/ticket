---
id: nes-831a
status: open
deps: []
links: []
created: 2026-01-20T22:30:09Z
type: task
priority: 2
assignee: Borjan Tchakaloff
---
# Explore hierarchical ticket IDs (parent/child coupling)

Currently parent-child relationships are stored in YAML metadata only. Children have independent IDs unrelated to their parent. This decoupling makes it hard to see hierarchy at a glance.

## Design

## Current State

Parent-child is metadata-only:
- Parent: `nes-fed1` (filename: `nes-fed1.md`)
- Child: `nes-a3b2` (filename: `nes-a3b2.md`) with `parent: nes-fed1` in YAML

No visual coupling in filesystem or IDs.

## Problem

- Can't see hierarchy from `ls .tickets/`
- Moving/reparenting a subtask doesn't change its ID
- No filename convention to indicate relationships

## Potential Solutions

### Option 1: Hierarchical filenames (breaks IDs on move)
```
nes-fed1.md
nes-fed1/subtask-1.md
nes-fed1/subtask-2.md
```
**Pros:** Clear hierarchy in filesystem
**Cons:** Moving breaks ID (filename changes), git history fragmented

### Option 2: ID prefixing (breaks on reparent)
```
nes-fed1.md
nes-fed1-1.md
nes-fed1-2.md
```
**Pros:** Hierarchy visible in ID, flat structure
**Cons:** Reparenting requires rename, breaks git history

### Option 3: Keep decoupled (status quo)
```
nes-fed1.md (parent)
nes-a3b2.md (child, has parent: nes-fed1 in YAML)
```
**Pros:** IDs stable, git history clean
**Cons:** Hierarchy only visible via metadata/commands

## Questions

- Is stable ID more important than visible hierarchy?
- How often do we reparent/move subtasks?
- Should `tk ls` show hierarchy visually even with flat IDs?
- Could we use symlinks/directories for organization without breaking IDs?

## Acceptance Criteria

Decision documented on whether to pursue hierarchical IDs or enhance tooling to show hierarchy with flat IDs

