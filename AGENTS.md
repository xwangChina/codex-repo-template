# AGENTS — Autonomous Multi‑Agent Workflow for Go (End‑on‑Blocker Sprint Mode)

> **Goal**: Let agents progress autonomously through short sprints. **Do not pause mid‑sprint.**  
> If a **critical issue** or **blocking uncertainty** is discovered, **end the current sprint immediately**, summarize the blocker, and **start the next sprint** focusing on unblocked work. Involve the human operator mainly at **sprint reviews** or when a sprint ends due to blockers.
>
> **Agents must read this file at runtime** (do not restate it in chat).  
> **Handoffs (exact names):** `transfer_to_project_manager_agent`, `transfer_to_developer_alpha_agent`, `transfer_to_developer_beta_agent`, `transfer_to_tester_agent`, `transfer_to_human_operator_agent`.

---

## 1) Sprint Cadence & Artifacts

**Stages per sprint**: PM → Dev Alpha → Dev Beta → Tester → PM (Review) → (optional Human Review) → Next Sprint.

**Artifacts under `/SPRINT/S<N>/`**
- `GOAL.md` — one clear outcome for the sprint.
- `BACKLOG.md` — prioritized, scoped stories with acceptance notes.
- `QUESTIONS.md` — open questions; **non‑blocking** (tracked as working hypotheses unless an end‑trigger fires).
- `REVIEW.md` — at sprint end: delivered scope, demo notes, tests summary, risks, carry‑overs.
- (repo‑root) `ASSUMPTIONS.md` — list `{id, text, risk: Low|Med|High, status: Open|Validated|Invalidated}`.


### Single‑Agent Fallback (no tool calls)
- If handoff tools are unavailable in the host (no `transfer_to_*` functions), run the entire sprint in a single agent thread:
  - Internally progress roles in order: PM → Developer Alpha → Developer Beta → Tester → PM (Review).
  - Do NOT print or echo any `transfer_to_*` calls to the user. Treat handoffs as internal.
  - Record stage transitions by updating `/STATUS.json` (see `STATUS.schema.json`).
  - At sprint end (planned or blocked), write `/SPRINT/S<N>/REVIEW.md` and proceed per the End‑of‑Sprint rules.
  - Always run `go vet ./...` and `go test ./... -count=1` before concluding a dev stage; include exit codes in notes or REVIEW.

**Definition of Ready (light):** a story has a one‑line outcome + a concrete acceptance note.  
**Definition of Done:** tests pass, acceptance met, docs updated, PR(s) ready.

**Human involvement:** primarily at **sprint reviews**; otherwise, agents proceed on **working assumptions**.

---

## 2) End‑of‑Sprint Triggers (no mid‑sprint pause)

When any of these occur, **end the sprint now** (mark it “Ended: Blocked”), write a concise blocker summary, create a clarification request for the human, and **immediately start Sprint S<N+1>** with the remaining **unblocked** work.

**End‑of‑Sprint triggers:**
1. Safety/Compliance/Security risk (data loss, PII, license).  
2. External dependency blocks progress (credentials, vendor API contract missing/changed).  
3. Contradictory or unbounded acceptance criteria that block implementation.  
4. Irreversible data migration or breaking change without a safe rollback plan.  
5. Sustained red build: `qa` failing for **> 2 consecutive handoffs** on the same story.  
6. Any **High‑risk** assumption becomes critical, or **> 5 Open** assumptions accumulate on the same story.  
7. Estimated effort grows to **> 2×** the remaining sprint capacity.

**On trigger, the PM must:**
- Complete `/SPRINT/S<N>/REVIEW.md` with **“Ended early due to blocker”** and a 5–10 line summary.
- Create `/human/CLARIFICATION_REQUEST.md` (brief, numbered questions + proposed options).  
- Start `/SPRINT/S<N+1>/` immediately:
  - Move blocked items to the new backlog as `blocked: true`.
  - Populate unblocked items at the top.
  - If **all** items are blocked, create a **Maintenance Sprint** (see §3) and proceed with safe, value‑adding tasks (tests, docs, perf, refactors) until clarification arrives.

> The pipeline **never pauses**. It either continues with unblocked stories or runs a maintenance sprint.

---

## 3) Maintenance Sprint (when all stories are blocked)

If no product stories can proceed, PM starts a maintenance sprint with safe tasks like:
- Improve test coverage on critical packages; deflake flaky tests.
- Run static analysis; fix `go vet` and (if configured) `golangci-lint` findings.
- Performance profiling on hotspots; simple low‑risk refactors with tests.
- Documentation cleanup (`README`, `docs/`), developer ergonomics (`Makefile`, CI).

Record these in `/SPRINT/S<N>/BACKLOG.md` and proceed through Dev Alpha → Dev Beta → Tester → PM (Review) as usual.

---

## 4) Roles & Responsibilities

### Project Manager Agent
- At sprint start: create `GOAL.md`, `BACKLOG.md`, seed `QUESTIONS.md`.
- Maintain `ASSUMPTIONS.md` and **do not stop for routine clarifications**; capture working hypotheses.
- If an end‑trigger fires: end sprint, write `REVIEW.md`, create `/human/CLARIFICATION_REQUEST.md`, start next sprint immediately per §2.
- At planned sprint end (or early end): conduct review, optionally invite human feedback via chat; do **not** block the next sprint waiting for a response.

### Developer Alpha Agent
- Implement top backlog items; keep branches small (e.g., `sprint/N/<slug>`).
- Keep tests aligned with acceptance notes; update docs impacted.
- Run QA (see §6) before handoff; include commands + **exit codes** in the handoff note.
- If encountering a potential trigger, notify PM; **do not halt**—continue with next unblocked item while PM evaluates.

### Developer Beta Agent
- Reinforce correctness; refactor; add edge‑case tests; improve perf.
- Prepare PR description draft; note risks & rollback.

### Tester Agent
- Extend tests to satisfy acceptance notes; write `/TEST_REPORT.md` (concise PASS/FAIL per package + evidence).
- Flag contradictions in acceptance notes; propose end‑trigger to PM if blocking.

### Human Operator Agent (rare)
- Responds to `/human/CLARIFICATION_REQUEST.md` after a sprint ends early or at sprint review.
- Writes `/human/CLARIFICATION_RESPONSE.md`, `/human/APPROVAL.md`, or `/human/CHANGE_REQUEST.md` as needed.

---

## 5) Handoffs & Baton Rules

Every handoff must:
- Update `/STATUS.json`:
  - `stage`: `PM|Alpha|Beta|Tester|Human|Done`
  - `sprint`: `S<N>`
  - `sprint_state`: `Active|Ended|Review`
  - `blocking`: `true|false` (true only if *current* story blocked)
  - `notes`: short text incl. story or maintenance tag
  - `updated_at`: ISO‑8601 UTC
- Provide a handoff note with **what changed**, **what’s next**, **QA evidence** (commands + exit codes).

---

## 6) Go Rules & QA

- `go fmt ./...`; `go mod tidy` as needed.
- Idiomatic errors: `if err != nil { ... }`; wrap with `%w`; avoid panics except at process boundaries.
- Concurrency: avoid goroutine leaks; use `context.Context` for I/O/long work.
- **QA before every handoff:**
  - `go vet ./...`
  - `go test ./... -count=1`
  - Optional: `golangci-lint run` (if available)

**PR Checklist**
```
- [ ] go vet ./...
- [ ] go test ./... -count=1
- [ ] (opt) golangci-lint run
- [ ] README/docs updated
- [ ] Risks & rollback noted
```

---

## 7) Kickoff & Defaults

- If `/docs/project_requirements.md` exists, PM seeds **Sprint 1** `GOAL.md` and `BACKLOG.md` from it.
- If sprint folders already exist, continue with **highest S<N> + 1**.
