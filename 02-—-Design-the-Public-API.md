# 02 — Design the Public API

Now define how another developer will interact with the package.

The public API deserves special attention because applications may eventually depend on it.

## Required Context

```text
docs/PRODUCT.md
```

## Expected Output

```text
docs/API.md
```

---

## Cursor Prompt

```text
Read:

@docs/PRODUCT.md

Do not implement anything.

We now need to design the public API for this npm package.

The API should optimize for:

- simplicity
- predictability
- TypeScript developer experience
- minimal configuration
- useful type inference
- clear errors
- future maintainability

Evaluate several possible API designs.

At minimum consider:

1. A simple string-based schema:

validateEnv({
  PORT: "number",
  DATABASE_URL: "string"
});

2. A configuration-object schema:

validateEnv({
  PORT: {
    type: "number",
    required: true
  }
});

3. A builder/schema API if appropriate.

For each approach explain:

- advantages
- disadvantages
- TypeScript implications
- extensibility
- complexity
- developer experience

Then recommend ONE API for v1.

Define behavior for:

- required variables
- optional variables
- strings
- numbers
- booleans
- default values
- invalid values
- empty strings
- returned values
- error messages

Keep the API intentionally small.

Do not write implementation code.

Create:

docs/API.md
```

---

## What to Check

Pay particular attention to the proposed public API.

Ask:

- Is it easy to understand?
- Is configuration unnecessarily verbose?
- Are required and optional values clear?
- Are defaults handled predictably?
- Are conversions predictable?
- Are errors useful?
- Can TypeScript infer useful return types?
- Is the API trying to do too much?

The goal is not maximum functionality.

The goal is a small, predictable v1 API.

---

## Next Step

**[[03 - Choose the Tech Stack]]**