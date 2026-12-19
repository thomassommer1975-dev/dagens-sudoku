# Sommer software bootstrap

## Goal
Make a new or existing repository READY TO BUILD with the smallest reusable infrastructure that is actually needed.

The bootstrap is idempotent: inspect first, then add only what is missing. Never overwrite a working project convention merely to match this template.

## Authority
1. The concrete project's active product/master source.
2. Locked GitHub issue / STARTBLOK for the current work.
3. GitHub `main` for committed technical truth.
4. Historical material only when specifically relevant.

No project inherits another project's prices, policies, architecture assumptions, provider choices or product behavior.

## Bootstrap sequence

### 1. Inspect
Record:
- repository/default branch and current SHA;
- stack/package manager if any;
- existing CI/workflows;
- deploy/preview integration if any;
- database/auth/email/external services if any;
- existing agent instructions;
- current secrets/config requirements without exposing secret values.

Classify each item as PRESENT, CONFIGURED, VERIFIED, NOT VERIFIED or BLOCKED.

### 2. Shared agent guardrails
Use the root `AGENTS.md` unless the existing repository already has stricter, compatible instructions.

### 3. Codex GitHub review
If the OpenAI GitHub integration is available for the repository, verify it with a harmless PR and:

`@codex review`

A connector response proves triggering/access. A completed actual review proves VERIFIED. Quota exhaustion or another external limit is BLOCKED, not VERIFIED.

### 4. Claude PR review
Install `.github/workflows/claude-pr-review.yml`.

Authentication is intentionally not stored in the repository. Preferred repository secret:

`CLAUDE_CODE_OAUTH_TOKEN`

Fallback supported by the workflow:

`ANTHROPIC_API_KEY`

If the secret is missing, Thomas adds it manually in GitHub Actions secrets. ChatGPT never asks Thomas to paste the token into chat.

Verify with a harmless PR and the smoke launcher in the section below.

### 5. Claude smoke test
Use a fresh PR comment:

```text
@claude review

SMOKE TEST ONLY — do not perform a substantive review.

Read-only. Confirm that you can:
1. identify this PR;
2. report the current PR head SHA;
3. read the PR diff/repository context;
4. read GitHub Actions/CI status if available.

Do not modify files, commit, push, merge, deploy, migrate, or change repository state.

Reply only with:
SMOKE PASS or SMOKE FAIL
PR head: <sha>
Repo/diff access: yes/no
CI access: yes/no
Any setup error: <brief or none>
```

VERIFIED requires a successful workflow run and a bot response with the correct PR head.

### 6. CI
Do not copy a generic CI workflow blindly.

Derive CI from the actual stack. At minimum, run the project's real automated checks that materially protect the codebase, for example tests, lint, typecheck and build when those commands exist.

A skipped or unavailable environment-dependent suite must be reported as NOT VERIFIED, not silently treated as green.

### 7. Preview/deploy
Only configure preview/deploy when the project needs it.

A connected hosting provider is not authorization to deploy production. Preview, production deploy and production migration are separate states and permissions.

### 8. External state
For databases, auth, email, payments or other providers:
- prefer isolated/dev/test resources for validation;
- never copy production credentials into preview blindly;
- document required environment variable names, not secret values;
- keep live/irreversible boundaries explicit.

### 9. Project control plane
For a significant build block, create one locked STARTBLOK using `docs/startblock-template.md`.

The project's active master stores current product/workflow state. This template stores only the shared method.

## READY TO BUILD
A repository may be called READY TO BUILD when:
- authoritative product source is identified;
- default branch/current SHA are known;
- agent guardrails are present or consciously superseded;
- implementation owner is explicit;
- Codex review path is VERIFIED or explicitly NOT APPLICABLE / BLOCKED with reason;
- Claude review path is VERIFIED or explicitly NOT APPLICABLE / BLOCKED with reason;
- relevant CI has a known status;
- required preview/deploy path has a known status if applicable;
- secrets/config gaps are explicit;
- no unresolved product decision is being guessed.

READY TO BUILD does not mean READY TO MERGE, READY TO DEPLOY or READY FOR PRODUCTION.
