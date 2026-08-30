# 09 — Build With Cursor

Implementation can now begin.

Instead of asking Cursor to build everything at once, implement one phase from the implementation plan at a time.

---

# Prompt 1 — Implement a Phase

```text
Read:

@docs/IMPLEMENTATION-PLAN.md

Also follow all project rules and relevant documentation in @docs.

Implement ONLY the first incomplete phase of the implementation plan.

Requirements:

- do not implement future phases
- do not add undocumented features
- keep changes minimal
- follow the documented architecture
- preserve the agreed public API
- add the tests required for this phase
- run the relevant verification commands
- fix failures caused by your changes

When finished:

1. Summarize exactly what changed.
2. List files created or modified.
3. Report tests/verification commands executed.
4. Report any failures honestly.
5. Do not continue to the next phase.
```

---

# Prompt 2 — Review the Completed Phase

After Cursor finishes the phase:

```text
Review the completed phase against:

@docs/PRODUCT.md
@docs/API.md
@docs/ARCHITECTURE.md
@docs/TESTING.md
@docs/SECURITY.md

Check for:

- missing requirements
- undocumented behavior
- unnecessary complexity
- TypeScript problems
- security issues
- incorrect tests
- public API changes

Fix only problems related to this phase.

Run verification again.

Do not start the next implementation phase.
```

---

# Prompt 3 — Continue

Once the phase has been reviewed:

```text
Proceed with the next incomplete phase from:

@docs/IMPLEMENTATION-PLAN.md

Follow the same implementation and verification requirements.

Stop when that phase is complete.
```

Repeat this process until the implementation plan is complete.

---

## Manual Verification

After implementation, run the project's configured verification scripts.

For example:

```bash
npm test
npm run typecheck
npm run lint
npm run build
```

The exact script names depend on the final `package.json`.

> A successful AI response is not a replacement for running the verification commands.

---

## Next Step

**[[10 - Review AI Code]]**