# Bootstrap verification

This file records verification of the template infrastructure itself. It is not copied as product truth into future projects.

## Template source
- Main SHA promoted before this verification: `5220216630533738a4e68ac510bab43055d57b4a`
- Claude workflow source is byte-identical to the workflow smoke-tested in `thomas-booking` and `sommer-web` before being promoted here.
- Canonical bootstrap skill source: `skills/software-project-bootstrap/SKILL.md`.

## Current verification
- GitHub connector repository access: VERIFIED.
- Template bootstrap files on `main`: VERIFIED.
- Codex GitHub trigger/access: VERIFIED — the bot responded to an explicit `@codex review` request on PR #1.
- Codex substantive review: BLOCKED by current code-review usage limit at the time of bootstrap.
- Claude workflow presence on default branch: VERIFIED.
- Claude OAuth + repository/diff access: VERIFIED on PR #2. Workflow run `37607851408` completed successfully and Claude reported the exact then-current PR head `d858fe73458a23227d365de0a373a1efd038b15a`, with repo/diff access and CI API access.
- Stack-specific CI: N/A — this template is intentionally stack-neutral.
- Preview/deploy: N/A — no application is deployed from this template.

## Final-head rule
Because this verification record itself changes the PR head, the final PR head must receive one last Claude smoke test before merge. That final test must report the exact final SHA.

## Promotion rule
Future projects must run their own smoke verification. They may reuse this workflow and procedure, but must not inherit VERIFIED status from this repository.
