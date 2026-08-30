# 10 — Review AI Code

Implementation passing its tests does not mean the package is automatically ready for release.

Perform a separate pre-release review.

---

## Prompt 1 — Review

```text
Perform a pre-release code review of the entire package.

Read:

@docs/PRODUCT.md
@docs/API.md
@docs/ARCHITECTURE.md
@docs/TESTING.md
@docs/SECURITY.md

Then inspect the actual implementation.

Do not modify files yet.

Review specifically for:

- correctness
- undocumented behavior
- API inconsistencies
- TypeScript issues
- security problems
- secret leakage
- edge cases
- unnecessary dependencies
- unnecessary abstractions
- dead code
- weak tests
- package export issues
- Node.js compatibility
- build-output problems

Classify findings as:

CRITICAL
HIGH
MEDIUM
LOW

For each finding provide:

- file
- problem
- why it matters
- recommended fix

If something is correct, do not invent a problem merely to produce findings.

Do not modify files.
```

---

## Prompt 2 — Fix Confirmed Problems

Review Cursor's findings yourself first.

For confirmed critical and high-priority issues:

```text
Fix only the confirmed CRITICAL and HIGH issues from the review.

Preserve the documented public API unless fixing a confirmed correctness
or security problem requires a change.

Update tests where necessary.

Then run:

- tests
- type checking
- linting
- build

Report results.

Do not publish anything.
```

---

## Next Step

**[[11 - Create README]]**