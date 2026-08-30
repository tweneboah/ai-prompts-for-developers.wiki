# 14 — Release Checklist

The package has been implemented, built, packed, and tested from another project.

Now perform a final release-readiness review.

---

## Cursor Prompt

```text
We are preparing version 1.0.0 for its first public npm release.

Do not publish anything.

Perform a final release-readiness check.

Verify:

PRODUCT
- implementation matches PRODUCT.md
- no undocumented v1 features

API
- public API matches API.md
- README examples match actual behavior

QUALITY
- tests pass
- type checking passes
- linting passes
- build passes

SECURITY
- no secrets
- no environment-variable values leaked in errors
- no accidental credential files
- dependencies reviewed

PACKAGE
- package.json metadata valid
- package name correct
- version correct
- exports correct
- type declarations included
- required dist files included
- unnecessary files excluded

DOCUMENTATION
- README accurate
- installation command correct
- examples verified

CONSUMER TEST
- npm pack successful
- generated tarball installed successfully in external test project
- runtime import works
- TypeScript usage works if applicable

Return a checklist using:

PASS
FAIL
WARNING

Do not publish.
```

---

## Release Rule

Do not publish while confirmed failures remain.

Investigate warnings before deciding whether they are acceptable.

Publishing remains a manual developer decision.

---

## Next Step

**[[15 - Publish to npm]]**