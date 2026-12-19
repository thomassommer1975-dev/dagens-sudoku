# <Gate / feature> — STARTBLOK

## Target
Repository:
Base:
Working branch / PR:
Exact review head when frozen:

## Goal
What user/business outcome this block must achieve.

## Authority
List the current product/master source and the GitHub issue/spec that governs this block.

## Locked rules
Only rules already decided. Do not invent missing product behavior.

## Non-goals
Explicitly state adjacent work that must not slip into this block.

## Implementation owner
Name the single implementation owner/environment.

## Acceptance
Concrete observable outcomes.

## Validation
List the actual checks needed: unit/integration/E2E/real provider/manual/browser/concurrency/etc. Mark environment-dependent proof separately.

## Reviewer brief
Ask the independent reviewer to inspect the exact diff/state and try to disprove the important invariants.

## Boundaries
State which actions are not authorized by a green result, such as merge, production deploy, migration, import, cutover or destructive operations.

## Evidence status
Use:
- VERIFIED
- IMPLEMENTED, NOT VERIFIED
- NOT VERIFIED
- BLOCKED
- N/A WITH REASON

Do not convert missing evidence into PASS.
