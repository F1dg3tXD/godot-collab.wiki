# Fork and Merge Sync (design proposal)

Status: **design only** — not implemented. Builds on the existing host-workspace and Git-presence modes.

## Goal

Let two or more people who each have their own checkout of the same project (a fork, branch, or diverged copy) collaborate without one side silently overwriting the other. This is distinct from host-workspace mode, where the host's project is authoritative, and from Git-presence mode, where Git moves commits.

## Core idea: three-way merge, host as coordinator

1. On join, host and client exchange a **base snapshot id** (the last common project state they both agree on, e.g. a commit hash or a saved manifest hash).
2. Each side computes its local changes against that base: added/modified/deleted files and scene revisions.
3. The host merges:
   - **One side changed a file** → accept that version.
   - **Neither changed** → keep base.
   - **Both changed identically** → keep the shared version.
   - **Both changed differently** → mark the file as a **conflict**; do not overwrite either copy. Surface it in the dock with both versions available (`.ours`/`.theirs` or a conflict list).
4. Text files (`.tscn`, `.tres`, `.gd`, `.cfg`) may use a line-level three-way merge; binary/unknown files are whole-file only.
5. After file merge, scene node-id tables and revisions are reconciled per scene; conflicting scene edits become conflicts rather than silent drops.

## Safety rules

- Never overwrite a file that has uncommitted local changes without a conflict record.
- Never execute transferred content.
- All paths go through `CollabPathGuard`.
- Conflicts are visible and reversible; the user decides.

## Phases

1. **File-level three-way merge** (manifest + hashes + conflict list).
2. **Scene-level merge** (snapshot + op replay + node-id reconciliation).
3. **UI** (conflict browser, resolve/keep-both, status reporting).

## Open questions

- How to detect the common base when no shared commit exists (hash the whole project manifest?).
- How to handle renamed files (rename detection vs delete+add).
- Whether to integrate with Git directly or stay VCS-agnostic.
