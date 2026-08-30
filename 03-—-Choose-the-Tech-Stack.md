# 03 — Choose the Tech Stack

With the product and public API defined, select the tooling used to develop, test, build, and distribute the package.

## Required Context

```text
docs/PRODUCT.md
docs/API.md
```

## Expected Output

```text
docs/TECH-STACK.md
```

---

## Cursor Prompt

```text
Read:

@docs/PRODUCT.md
@docs/API.md

Do not implement anything.

We need to select the technical stack for this npm package.

Constraints:

- TypeScript-first
- modern Node.js
- public npm package
- small package size
- minimal runtime dependencies
- strong type declarations
- simple development workflow
- automated unit tests
- easy npm publishing
- good compatibility with modern JavaScript projects
- maintainable by one developer
- friendly to AI coding agents

Evaluate and recommend:

- supported Node.js version
- package module strategy
- TypeScript configuration
- build tool
- testing framework
- linting strategy
- formatting strategy
- package manager
- package output structure
- source-map strategy
- declaration-file strategy
- npm package files strategy

Prefer boring, proven tooling over unnecessary complexity.

For every decision:

1. Recommend one primary choice.
2. Explain why.
3. Mention the main tradeoff.
4. Reject unnecessary alternatives.

Do not install anything.

Do not write implementation code.

Create:

docs/TECH-STACK.md
```

---

## What to Check

Review whether each tool actually solves a requirement.

Be careful of:

- unnecessary runtime dependencies;
- overly complicated build systems;
- supporting too many module formats without a reason;
- tools added only because they are popular;
- overlapping tools performing the same job.

The package should remain easy to maintain.

---

## Next Step

**[[04 - Design the Architecture]]**