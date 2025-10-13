# Codex Agent Collaboration Guide (Template)

This template mirrors the multi-agent workflow used in the go-log-parser project. Update the scoped paths once you copy the repository to fit your domain, but keep the guardrails intact so Codex Cloud agents can coordinate effectively.

## Workflow Expectations
- Select tasks marked **Ready** in `docs/30_sprint_plan.md`.
- Practice test-driven development: add or update tests first, mapping them to the acceptance criteria in `docs/10_requirements.md`.
- Stay inside your assigned scope (see **Roles**). Update `docs/20_spec.md` when public contracts or schemas change.
- Create one feature branch per task using `feat/${task_id}-${slug}` (or `fix/...`, `chore/...` when appropriate). Do **not** auto-open PRs.
- Run project-level checks (e.g., `go test ./...`, `go vet ./...`) before handing the task back. Capture notable coverage changes in `QA_REPORT.md` if you act in a QA capacity.

## Shared Guardrails
- Keep diffs review-friendly (<300 LOC when practical).
- Do not commit secrets or credentials.
- Maintain deterministic tests; prefer fixtures committed under `testdata/`.
- Whenever interfaces or configs move, update `docs/20_spec.md` and summarize the impact in the task notes.

## Roles
Update the scopes to match your codebase before starting a new sprint.

### PM
- Maintain the sprint plan in `docs/30_sprint_plan.md`, highlighting statuses, risks, and upcoming work.

### BA
- Keep `docs/10_requirements.md` authoritative with numbered acceptance criteria and edge cases.

### Dev-Format
- Own format parsers under `internal/formats/**` and related fixtures in `testdata/**`. Ensure new formats stay aligned with the schema documented in `docs/00_vision.md`.

### Dev-Registry
- Manage provider mappings under `internal/providers/**` and configuration files such as `configs/streams.yaml`.

### Dev-Pipeline
- Maintain ingestion, state management, and writer logic across `internal/ingest/**`, `internal/state/**`, and `internal/writer/**`.

### Dev-Infra
- Own CI, tooling, and shared tests (`.github/workflows/**`, `Makefile`, `tests/**`). Ensure linting and automated checks stay green.

### QA
- Link tests to acceptance criteria, execute `go test ./... -cover`, and document findings in `QA_REPORT.md`. Flag regressions immediately and coordinate follow-up branches instead of relying on PR comments.

Refer to role-specific playbooks stored in `.agents/*.md` if you add them later.
