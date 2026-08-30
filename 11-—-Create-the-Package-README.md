# 11 — Create the Package README

The README is one of the first things developers will see when they discover the package.

It must describe the **real implementation**, not features the AI assumes exist.

---

## Cursor Prompt

```text
Read:

@docs/PRODUCT.md
@docs/API.md

Inspect the final public API from the source code.

Create a polished README.md for developers who discover this package
on npm or GitHub.

Include:

- package name
- one-sentence value proposition
- installation
- quick start
- API usage
- required variables
- optional variables
- defaults
- supported types
- error behavior
- TypeScript example
- practical example
- supported Node.js version
- limitations of v1
- contribution information if appropriate
- license

Do not document features that do not exist.

Examples must use the real public API.

Keep the README easy to scan.

After writing it, verify every code example against the implementation.
```

---

## What to Check

Verify:

- installation command;
- imports;
- configuration examples;
- supported types;
- defaults;
- error examples;
- Node.js requirements;
- TypeScript examples.

Documentation is part of the package's public interface.

---

## Next Step

**[[12 - Prepare npm Package]]**