# Instructions for AI agents working in this repository

This repository is PUBLIC: the evidence packs of the NEO AI Evaluations and the code that verifies them.

1. Branch `area/short-description`, pull request to `main`, verify with `git ls-remote origin <branch>`. Never push to
   `main` directly, never force-push. Merge follows Founder rule 11 (section below). Then a NEW verified version folder on
   the Founder's Mac: `~/Desktop/IPO/CLAUDE/NEOLABS_PROOFS/<YYYY-MM-DD_HH-mm-ss>_<short-commit>/` (never overwrite),
   indexed in `VERSIONS.md`.
2. Before every push: `node verify/cli.mjs verify packs/<test>` for every pack touched; the `proofs` workflow runs on
   every pull request.
3. Never put a secret, token, password, client data, prompt, answer or reviewer name in any file. English only, plain
   hyphens.
4. Permanent public records (Zenodo DOI, Hugging Face, Internet Archive, Kaggle, OSF inputs of the `proofs` workflow)
   are publications: they stay on the Founder's go.

## Founder rules 11 and 12 (2026-12-09)

- **Rule 11.** Merge and production deploy through this repository's own CI/CD are pre-authorized, with no new written
  request, when: all checks are green on the commit (tests, lint, typecheck, build), the secret scan is clean, staging
  goes first, `HANDOVER/CURRENT_HANDOVER.md` is updated, the rollback revision is named, and post-deploy checks
  (healthcheck, protected routes, ERROR logs) pass; on any failure, roll back at once, then report. Billing, DNS, IAM,
  secret values and env vars that change cost or behaviour stay with the Founder. Ask before merging a destructive or
  irreversible migration, payment or financial code, authentication and permissions, or real client data.
  `permissions.ask`, `permissions.deny` and claude-guard are unchanged: manual deploy commands stay gated; production
  goes through merge, then CI.
- **Rule 12.** Write every produced file directly to its destination under `~/Desktop/IPO/CLAUDE/` (project folder; data
  backups in `_BACKUPS/`), never as a download card; verify its existence, size and SHA-256 there and give its path.
- Source: `~/Desktop/IPO/CLAUDE/PERMANENT_RULES.md` rules 11 and 12; neo-ai-origin ADR-0174.
