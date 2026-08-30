# 06 — Security Review

Environment variables frequently contain credentials and secrets.

Before implementation, identify ways the package or publishing workflow could accidentally expose sensitive information.

## Expected Output

```text
docs/SECURITY.md
```

---

## Cursor Prompt

```text
Read all files inside @docs.

Do not implement anything.

Perform a security and package-safety review.

Focus especially on:

- environment-variable secrets
- accidental logging of secret values
- error-message leakage
- prototype pollution risks if applicable
- unexpected user-controlled property names
- runtime dependency risk
- package publication safety
- accidental publishing of .env files
- accidental publishing of credentials
- package scripts
- dependency supply-chain surface
- safe error behavior

The package must NEVER include secret environment-variable values in
validation error messages.

Recommend safeguards for both the library and npm publishing workflow.

Create:

docs/SECURITY.md

Keep recommendations proportional to this small package.
```

---

## Important Requirement

Validation errors may identify a variable:

```text
JWT_SECRET is required
```

They should not expose its actual secret value.

---

## Next Step

**[[07 - Implementation Plan]]**