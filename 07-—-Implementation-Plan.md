# 07 — Implementation Plan

The specifications are now ready to be converted into small implementation phases.

Cursor will later execute these phases individually.

## Expected Output

```text
docs/IMPLEMENTATION-PLAN.md
```

---

## Cursor Prompt

```text
Read all documentation inside @docs.

Do not write implementation code yet.

Create a complete implementation plan for smart-env-check.

Break implementation into small verifiable phases.

Each phase should contain:

- objective
- files created or modified
- behavior implemented
- tests required
- verification commands
- completion criteria

The plan should cover:

project initialization
TypeScript configuration
package metadata
core types
validation
value parsing
errors
exports
unit tests
linting
build
README documentation
npm package configuration
local package testing
pre-publish verification

Keep each phase small enough that an AI coding agent can implement
and verify it safely.

Create:

docs/IMPLEMENTATION-PLAN.md

Do not implement the plan.
```

---

## What to Check

A good plan should contain small phases that can be independently verified.

Avoid phases such as:

> Build the entire package.

Each phase should have a clear completion condition.

---

## Next Step

**[[08 - Cursor Rules]]**