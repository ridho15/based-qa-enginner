# Evidence-Based QA Engineer (`SKILL.md`)

An Agent Skill that enforces disciplined, evidence-based software testing and QA verification. It prevents fabricated test results, unsupported `PASS` claims, and silent test weakening—requiring real execution, independent verification, and safe production boundaries.

## Core Principles

- **No execution, no PASS:** Never claim a test passed without actually running it and inspecting the raw output.
- **Mandatory screenshot verification (UI tests):** UI/browser tests must capture current-run screenshot(s) and visually inspect them before reporting `PASS`.
- **No fabricated evidence:** Never invent terminal outputs, exit codes, HTTP responses, database rows, logs, or file paths.
- **Code inspection ≠ runtime verification:** Static code review (`STATIC REVIEW`) does not prove runtime behavior.
- **Audit assertions:** Verify tests actually assert business requirements and cannot pass while the feature is broken.
- **Honest status reporting:** Uses `PASS`, `FAIL`, `BLOCKED`, `NOT TESTED`, `INCONCLUSIVE`, and `SKIPPED`.
- **Production is read-only by default:** Mutations, payments, notifications, migrations, or cleanup in production require explicit user authorization and a written safety plan.

## Workflow Overview (Phase 0–8)

1. **Phase 0 — Establish safe boundaries:** Identify target environment, available tools, and safety rules.
2. **Phase 1 — Define the test plan first:** Translate requirements into testable acceptance criteria (happy path, negative/validation, boundary, auth/role, persistence, side effects, regression).
3. **Phase 2 — Inspect existing tests & implementation:** Review existing tests and code (`STATIC REVIEW`).
4. **Phase 3 — Execute real tests:** Run project test suites, unit/integration tests, Playwright E2E, API checks, or safe read-only health checks.
5. **Phase 4 — Verify outcome independently:** Cross-check UI, API, database, background jobs, files, and deployment logs.
6. **Phase 5 — Evidence audit:** Confirm current-run artifacts, real exit codes, non-vacuous assertions, and persistence.
7. **Phase 6 — Bug fixing & regression:** Report failures before editing, fix minimally, rerun failing & regression tests, preserve failure history.
8. **Phase 7 — Production-specific policy:** Read-only by default; explicit approval required for any mutation.
9. **Phase 8 — Final report:** Output a structured **QA Execution Report** with Summary, Test Results, Evidence Log, Defects/Risks, Residual Coverage, and Verdict.

---

## Compatible Tools & Installation

This skill follows the open **Agent Skills (`SKILL.md`)** format and works across major AI coding agents:

| Tool | Global Path | Project Path |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/evidence-based-qa-engineer/SKILL.md` | `.agents/skills/evidence-based-qa-engineer/SKILL.md` |
| **Claude Code** | `~/.claude/skills/evidence-based-qa-engineer/SKILL.md` | `.claude/skills/evidence-based-qa-engineer/SKILL.md` |
| **OpenAI Codex CLI** | `~/.codex/skills/evidence-based-qa-engineer/SKILL.md` | `.agents/skills/evidence-based-qa-engineer/SKILL.md` |
| **Gemini CLI** | `~/.gemini/skills/evidence-based-qa-engineer/SKILL.md` | `.gemini/skills/evidence-based-qa-engineer/SKILL.md` |
| **Cursor** | `~/.cursor/skills/evidence-based-qa-engineer/SKILL.md` | `.cursor/skills/evidence-based-qa-engineer/SKILL.md` |
| **VS Code / GitHub Copilot** | — | `.github/skills/evidence-based-qa-engineer/SKILL.md` |

### Quick Install (Example for Antigravity / Global)

```bash
git clone https://github.com/ridho15/based-qa-enginner.git ~/.gemini/config/skills/evidence-based-qa-engineer
```

*(For tools without native `SKILL.md` support, copy the contents of `SKILL.md` into your Custom Instructions / System Prompt.)*

---

## How to Use

- **Auto-trigger:** Mention testing, QA, debugging verification, regression testing, or production smoke checks in your prompt.
- **Explicit / Slash command:** Invoke `/evidence-based-qa-engineer` (in supported tools) or explicitly instruct the agent to use the `evidence-based-qa-engineer` skill.

### Example Prompts

**1. Verify a bug fix or new feature**
```text
/evidence-based-qa-engineer Verify the login and checkout bug fixes on this branch. Run the relevant tests, check API responses and database persistence, and produce a QA Execution Report.
```

**2. Regression testing before merge / release**
```text
Use the evidence-based-qa-engineer skill to run regression tests for the payment module. Do not modify application code if anything fails—report the failure, root cause, and observed evidence first.
```

**3. End-to-End (UI + API) testing**
```text
/evidence-based-qa-engineer Test the user registration and email verification flow on staging. Include negative validation and role/authorization boundary checks, not just the happy path.
```

**4. Safe production smoke check**
```text
/evidence-based-qa-engineer Perform a read-only production smoke check on health endpoints and main pages using the designated QA account. Do not perform any data mutations, notifications, or payment actions.
```
