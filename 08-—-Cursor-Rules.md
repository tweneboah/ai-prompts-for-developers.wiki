# 08 — Cursor Rules

The repository now contains several specifications.

This step creates persistent instructions that future Cursor agents should follow while working on the project.

---

## Cursor Prompt

```text
Read all files in @docs.

Create appropriate Cursor project rules for this repository.

The rules should guide future AI agents to:

- read the specification before changing behavior
- preserve the documented public API
- keep the package intentionally small
- avoid unnecessary runtime dependencies
- never expose environment-variable secret values
- write or update tests when behavior changes
- run tests after implementation changes
- run type checking
- run linting where configured
- run the package build
- never publish to npm automatically
- never change package versions automatically unless explicitly asked
- avoid introducing features outside PRODUCT.md
- prefer simple implementation over unnecessary abstraction

Do not implement product functionality.

Use the current Cursor project-rules format supported by this project.
```

---

## What to Check

Review the generated rules.

They should guide Cursor without becoming another giant specification.

Pay particular attention to these restrictions:

- no automatic npm publishing;
- no automatic version changes;
- no undocumented features;
- no secret leakage;
- tests must accompany behavior changes.

---

## Next Step

**[[09 - Build With Cursor]]**