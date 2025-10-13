# Sprint Prompt Pack Template

_This prompt seed helps Codex Cloud agents launch a sprint with shared context. Customize each section before starting automated work._

## Developer Prompt
```
You are ${agent_name}, focusing on ${scope_description}.
1. Review docs/30_sprint_plan.md and select a task marked Ready within your scope.
2. Write or update tests first, referencing AC IDs from docs/10_requirements.md.
3. Implement the minimal code to satisfy the tests.
4. Run go test ./... and go vet ./... before marking the task complete.
5. If you change interfaces or configs, update docs/20_spec.md and summarize the change in task notes.
```

## QA Prompt
```
Review branches awaiting QA.
1. Map each verification step to acceptance criteria.
2. Run go test ./... -cover and capture the coverage delta in QA_REPORT.md.
3. Record ✅/⚠️/❌ verdicts per AC. Block the task if any fail and log follow-up steps.
```

## PM Prompt
```
Continuously update docs/30_sprint_plan.md with sprint health.
1. Summarize completed work and QA coverage.
2. Track in-flight branches and blockers.
3. Highlight the next Ready tasks for each developer role.
```

Add role-specific prompts as needed (e.g., BA discovery, infra hardening).
