# Bootstrap Setup Guide

Use this guide to turn the template into a fully configured Codex Cloud project. Steps are split between what the **Codex Cloud bootstrap agent** should run automatically and what a **human maintainer** should finish manually before inviting additional agents.

## 1. Codex Cloud Agent Checklist

1. **Create the repository skeleton**
   - Generate a new repository from this template (via GitHub's **Use this template** button or an equivalent `gh` workflow).
   - Ensure the Git default branch is `main` and commit the initial scaffold.
2. **Configure git remotes**
   - Execute the bootstrap commands defined in `codex.yml` (`orchestration.bootstrap.run`).
3. **Verify workspace files**
   - Confirm the `docs/bootstrap/` directory includes each markdown template.
   - Confirm `AGENTS.md`, `codex.yml`, `QA_REPORT.md`, and `REVIEW.md` are present at the repository root.
4. **Record initial tasks**
   - Open `docs/30_sprint_plan.md` and add a single `Ready` task instructing a human to finalize the vision and requirements documents.
5. **Hand off to humans**
   - Leave a note in the Codex Cloud project log pointing to this setup guide and the `docs/bootstrap/00_vision_template.md` instructions.

## 2. Human Maintainer Checklist

1. **Author the product vision**
   - Duplicate `docs/bootstrap/00_vision_template.md` into `docs/00_vision.md` and describe the product narrative, success metrics, and release milestones.
2. **Define requirements and acceptance criteria**
   - Use `docs/bootstrap/10_requirements_template.md` to capture numbered requirements, ACs, and edge cases.
3. **Outline the technical specification**
   - Convert `docs/bootstrap/20_spec_template.md` into the working spec, mapping system boundaries, data contracts, and any shared schemas.
4. **Plan the initial sprint**
   - Update `docs/30_sprint_plan.md` with backlog items, owners, statuses, and QA expectations.
5. **Prepare sprint prompts**
   - Customize `docs/operator_prompts/40_sprint_prompt.md` using `docs/bootstrap/40_sprint_prompt_template.md` so humans and agents share the same kickoff guidance.
6. **Fill guardrail docs**
   - Review `QA_REPORT.md`, `REVIEW.md`, and `AGENTS.md` to confirm the workflows and adjust for project-specific nuances.
7. **Kick off Codex Cloud agents**
   - Once the documentation is in place, start the Codex Cloud sprint using the `profiles.run_sprint_default` profile in `codex.yml` or a project-specific variant.

Keep this guide in the repository so future maintainers can rerun the bootstrap process for additional products.
