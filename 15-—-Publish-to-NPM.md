# 15 — Publish to NPM

Only continue after the release checklist and local consumer test pass.

Publishing changes the public npm registry, so keep this step under manual control.

---

# Authenticate

Log in:

```bash
npm login
```

Verify the active account:

```bash
npm whoami
```

Make sure the displayed account is the account that should own the package.

---

# Final Build

Run the project's verification commands again.

For example:

```bash
npm test
npm run typecheck
npm run lint
npm run build
```

Use the actual scripts configured by the project.

---

# Preview One More Time

```bash
npm pack --dry-run
```

Inspect the package contents.

---

# Publish

For an unscoped public package:

```bash
npm publish
```

For a public scoped package:

```bash
npm publish --access public
```

Example scoped package:

```text
@yourusername/smart-env-check
```

Follow npm's current authentication and account-security requirements when publishing.

---

# Do Not Stop Here

A successful publish command means npm accepted the release.

It does **not** yet prove that a fresh user can successfully install and use it.

Continue to final verification.

---

## Next Step

**[[16 - Verify Published Package]]**