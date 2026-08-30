# 01 — Understand the Product

Before creating source files, define exactly what the package is supposed to solve.

This step creates the main product specification that later Cursor sessions can reference.

## Expected Output

```text
docs/
└── PRODUCT.md
```

---

## Cursor Prompt

Copy the following prompt into Cursor:

```text
We are going to build a production-quality npm package.

Do not write implementation code yet.

PROJECT IDEA

Build a lightweight TypeScript npm package that validates environment
variables when a Node.js application starts.

Working package name:

smart-env-check

PROBLEM

Node.js applications often depend on environment variables such as:

DATABASE_URL
PORT
JWT_SECRET
NODE_ENV

Missing or invalid environment variables can cause applications to fail
later with confusing runtime errors.

The package should make applications fail early with clear,
developer-friendly validation errors.

TARGET EXPERIENCE

I want developers to eventually be able to write something similar to:

validateEnv({
  DATABASE_URL: "string",
  PORT: "number",
  DEBUG: "boolean"
});

But do not assume this API is final.

GOALS

- TypeScript-first
- Small and focused
- Excellent developer experience
- Minimal or zero runtime dependencies where practical
- Clear validation errors
- Useful TypeScript inference
- Works in modern Node.js projects
- Easy to test
- Easy to document
- Suitable for publishing publicly to npm
- Keep v1 intentionally small

YOUR TASK

Analyze the product before implementation.

Define:

1. The exact problem
2. Target developers
3. Primary use cases
4. Non-goals
5. Functional requirements
6. Expected package behavior
7. Edge cases
8. Error behavior
9. Initial public API proposal
10. Features that should NOT be included in v1

Challenge unnecessary complexity.

Do not write application code.

Create:

docs/PRODUCT.md

After creating the document, summarize the major product decisions
and any decisions that still require developer approval.
```

---

## What to Check

Review `docs/PRODUCT.md` before continuing.

Check that:

- the package solves one clear problem;
- version 1 remains small;
- unnecessary features have not been introduced;
- expected behavior is clearly defined;
- non-goals are documented;
- important decisions have not been left ambiguous.

If you disagree with a decision, fix it now.

Later prompts will use this document as project context.

---

## Next Step

**[[02 - Design the Public API]]**