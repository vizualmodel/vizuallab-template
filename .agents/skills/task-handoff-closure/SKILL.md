---
name: task-handoff-closure
description: Workflow for concluding bounded epics or tasks, updating HANDOFF.md, promoting enduring decisions to standing docs, and recording closure summaries.
---

# Task Handoff & Closure Workflow

Apply this workflow when pausing a multi-session task or closing a bounded epic/increment.

## 1. Promote Enduring Decisions & Prune Working Notes
- Update `SPECIFICATION.md`, `ARCHITECTURE.md`, and `VALIDATION.md` with any enduring architectural decisions, interface contracts, or validated findings produced during the task.
- Remove superseded working notes, temporary scratch plans, and obsolete workarounds from active documentation so standing documents stay concise and authoritative.
- Preserve source history, formal acceptance records, and irreplaceable validation evidence.

## 2. Update `HANDOFF.md` (For Continuing Work)
If work remains across sessions, write or update a concise `HANDOFF.md` at the repository root containing:
- **Current Revision:** Branch name and commit hash.
- **Completed Work:** Concrete deliverables and verified checks completed so far.
- **Outstanding Issues:** Unresolved blockers, failing tests, or open architectural questions.
- **Next Steps:** The immediate, bounded next increment so a fresh agent session can resume without reconstructing history.

## 3. Write Closure Record (For Completed Work)
When closing material work, produce a concise closure record containing:
- **Delivered Scope:** What was implemented and which acceptance criteria were met.
- **Actual Checks & Review Outcomes:** Exact tests, linters, benchmarks, and independent review results executed.
- **Known Limitations & Remaining Tasks:** Any deferred edge cases, untested regimes, or follow-up items.

*Note: Completing a closure record marks the engineering increment ready for review; final acceptance and publication remain explicit maintainer decisions.*