# 04 — Design the Architecture

Define how the internal source code will be organized without implementing it yet.

The architecture should match the size of the problem.

## Required Context

```text
docs/PRODUCT.md
docs/API.md
docs/TECH-STACK.md
```

## Expected Output

```text
docs/ARCHITECTURE.md
```

---

## Cursor Prompt

```text
Read:

@docs/PRODUCT.md
@docs/API.md
@docs/TECH-STACK.md

Do not implement anything.

Design the internal architecture of the package.

The package should remain small and easy to understand.

Define:

- source directory structure
- public entry point
- internal validation responsibilities
- type definitions
- error handling
- parsing/coercion responsibilities
- separation between public and internal APIs
- testing structure
- build output
- package export boundaries

Avoid:

- unnecessary classes
- unnecessary abstractions
- premature extensibility
- excessive files
- framework-style architecture
- features outside PRODUCT.md

Create:

docs/ARCHITECTURE.md

Include a proposed directory tree and briefly explain the responsibility
of every important file.

Do not create the actual files yet.
```

---

## What to Check

The architecture should be proportional to a small npm package.

Look for:

- unnecessary abstraction layers;
- excessive directories;
- premature plugin systems;
- duplicated responsibilities;
- internal modules accidentally becoming public APIs.

Simple is preferred.

---

## Next Step

**[[05 - Define Testing]]**