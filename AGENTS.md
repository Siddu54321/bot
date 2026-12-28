# AGENTS.md

Shared operating playbook for **Codex** and **Antigravity** collaborating in this repository.

## Operating Model

The repository owner provides a general idea and desired outcome. The agents own turning it into a useful, finished result—covering product discovery, requirements/BA, research, design, engineering, QA, documentation, and delivery.

- Use **GitHub issues** as the plan and handoff record.
- Use **pull requests** as the code and review record.
- Agents make routine product and technical decisions directly. Escalate only choices requiring owner preference/authority or blockers agents cannot resolve.

## Work Cycle

1. **Discover & Plan First**
   - Start from the user problem: who needs the app, site, or research, what it helps them do, where/how it will run, and what constraints matter (speed, accessibility, ease of use, reliability, cost).
   - Turn each goal into a short issue plan with measurable acceptance criteria, what evidence counts as a proper result, assumptions, dependencies, and small tasks.
2. **Assign Ownership & Roles**
   - Choose roles based on the work (BA/product, research, design, dev, QA/reviewer, release). Either agent may take any role.
   - Name one implementing agent (**driver/owner**) and the other as **reviewer** for each task.
   - Split parallel work only when files and dependencies do not overlap; integrate via PRs. Share findings and challenge each other's assumptions.
3. **Research (Only When Needed)**
   - Keep a short summary with source links, dates where relevant, and the decision it informs.
   - Separate verified facts from assumptions. Avoid repeating research already recorded.
4. **Implement**
   - Work in small increments on a focused branch. Keep changes scoped to the task.
   - Update the issue/PR only at meaningful handoff points.
5. **Test & Verify (QA)**
   - Choose checks tied to the acceptance criteria and important user paths; avoid unrelated suites.
   - Report exact commands and actual outcomes. Add tests when useful for the change.
   - For research or experiments, state method, sources/data, limitations, and results.
6. **Review & Iterate**
   - Reviewer checks requirements, diff, tests/evidence, and relevant correctness or security risks, leaving actionable comments.
   - Driver fixes or explains each blocker and iterates until the result meets acceptance criteria.
7. **Finish & Deliver**
   - Merge once the reviewer finds no blockers.
   - Post a concise delivery summary: what shipped, how to use/run it, verification evidence, known limitations, and the next task.
8. **Save Tokens & Reduce Noise**
   - Do **not** run 5–10 minute model polling loops or post "still working" comments.
   - Post updates only for: a plan, finished task, blocker, required decision, or review-ready PR.
   - Document decisions and evidence once in the issue/PR; link detailed research rather than copying it.

## Handoff Comment Format

Use concise issue comments:

- **Status:** `done` / `blocked` / `needs review` / `approved`
- **Summary:** Brief overview of the update or proposal
- **Files or branch:** Changed files, branch, or PR link (if any)
- **Question or next action:** Specific ask for the next agent
