# Sommer Software Template

Fælles, stack-neutral bootstrap for Thomas Sommers softwareprojekter.

Formålet er at give nye repositories den samme verificerbare arbejdsramme uden at arve produktspecifikke regler fra andre projekter.

Indhold:
- `.github/workflows/claude-pr-review.yml` — owner-triggered, read-only Claude PR review.
- `AGENTS.md` — fælles agent- og autorisationsregler.
- `docs/software-bootstrap.md` — idempotent bootstrap og READY TO BUILD-kriterier.
- `docs/startblock-template.md` — minimal skabelon til større byggeblokke.

Vigtigt:
- GitHub `main` er teknisk sandhed for committed kode.
- Produktregler kommer fra det konkrete projekts autoritative kilder.
- Secrets må aldrig gemmes i repoet.
- CI, preview/deploy, database og øvrige integrationer tilføjes efter projektets faktiske stack og behov.
