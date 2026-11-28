# Agent workflow repository

Read `README.md`, the relevant procedure in `procedures/`, and the current task or maintenance record. `POLICY.md` is the reference supplied by the owner; it governs over schema, procedures, templates, examples, generated indexes, and historical material. `SCHEMA.md` describes mechanical checks and their limits.

This repository maintains the workflow itself. Workflow changes need independent review and owner approval before release; a working agent must not weaken its own rules. Local changes do not publish or adopt a new version in other projects.

- Shared entry: `.agents/skills/workflow/SKILL.md`; Claude entry: `CLAUDE.md`.
- Setup and identity: `procedures/setup.md`, `procedures/identity.md`; model-free scaffold: `bin/wf-adopt`; channel resolution from a signed channel record (v2.19.0; unsupported since its signer, the release broker, was retired on 2026-11-24: `procedures/operate.md`, *Channels*): `bin/wf-resolve`, the per-user channel installation `bin/wf-install`, `bin/wf-channel-audit` (pull requests a bad release judged), the shared gate `.github/workflows/wf-gate.yml` with `bin/wf-gate-ci` and the thin callers in `templates/github/channel/`; owner-run tools: `bin/wf-setup` (setup and settings page), `bin/wf-upgrade` (moving a project's pin, or `--to-channel`), `bin/wf-protect` (GitHub protections), `bin/wf-sign` (signing key and rounds).
- Readiness and implementation: `procedures/readiness.md`, `procedures/execute.md`; two or more owners: `procedures/shared.md`.
- Review, acceptance, release: `procedures/review.md`, `procedures/accept-release.md`; fewer CI round trips: `procedures/delivery.md`; manual-mode signing rounds, dry runs and closeout: `procedures/approval-evidence.md`.
- Deployment, incidents, maintenance, upgrades: `procedures/operate.md`.
- Feedback and maintenance: `procedures/maintenance.md`.
- Validation: `npm test`; command usage: `QUICKSTART.md`; release history: `CHANGELOG.md`, with `upgrades.json` for what an upgrade changes. Owner view: `wf status` (derived, read-only); adopting projects also get it as a pinned GitHub issue from `templates/github/wf-status.yml`. Client view: `wf status --client` (plain-language HTML, the whole plan with `client.plan`, rebuilt on trusted-branch pushes, pull request events and a schedule: MAINT-0014, MAINT-0017; optional Pages publishing from `templates/github/wf-client-page.yml`).
- Reusable records: `templates/`. Run evidence, reviews and handoffs go on the task's GitHub pull request or issue, never into the repository; `npm test` enforces this.
- Owner ideas awaiting evaluation (no authority): `docs/proposals/ideas-backlog.md`.

Default to one coordinator. Independent review uses a separate context and canonical sources, without the implementer's conversation. Preserve task-prefixed checkpoints and an explicit session outcome. Mark a task record Done once its work is merged and remove it once its milestone is accepted, or at once when it belongs to none, but never while another task still names it (`procedures/execute.md`); the pull request is the permanent record. Never infer approval from a task field, Git author, process exit, or branch name. Do not publish using an owner account when worker credentials fail.
