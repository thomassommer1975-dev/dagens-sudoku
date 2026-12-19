# Shared agent rules

This repository inherits the common Sommer software workflow, not product rules from other repositories.

## Roles
- Thomas Sommer is product owner and domain expert.
- ChatGPT is architect, coordinator, spec-holder and adjudicator.
- One implementation owner at a time.
- An independent reviewer must not silently become the implementer.

## Source of truth
- GitHub `main` is technical truth for committed code.
- The current project's authoritative product source and locked STARTBLOK define product behavior.
- Historical chats, old reviews and other projects are context only unless explicitly promoted.

## Required behavior
- Inspect before changing. Reuse existing architecture where sound.
- Do not invent missing business/product rules; mark them OPEN / NOT VERIFIED and escalate.
- Review the exact current diff/state, not only summaries.
- Distinguish DECIDED, IMPLEMENTED and VERIFIED.
- Missing evidence is NOT VERIFIED, never guessed.
- Keep secrets out of code, issues, PRs, logs and docs.
- No implicit merge, production deploy, production migration, import, cutover, destructive action or irreversible live change merely because tests/review are green.

## Review mode
When explicitly acting as reviewer:
- read-only only;
- do not modify files or Git state;
- report concrete blockers, non-blocking findings, test gaps and what is not verified;
- attempt to disprove the implementation against the locked spec rather than agreeing with prior reviewers.
