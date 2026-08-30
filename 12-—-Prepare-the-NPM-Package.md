# 12 — Prepare the NPM Package

Before publishing, verify that the package metadata points to files that will actually exist in the distributed package.

---

# Review `package.json`

## Cursor Prompt

```text
Perform a publication-readiness review of package.json.

Do not publish anything.

Check:

- package name
- version
- description
- package type
- main entry
- module entry if applicable
- type declarations
- exports
- files
- engines
- scripts
- repository metadata if configured
- keywords
- license
- publishConfig if appropriate
- devDependencies
- runtime dependencies

Verify that every referenced build file will actually exist after
running the build.

Check for configuration that could cause consumers to receive broken
imports or missing TypeScript declarations.

Also verify that the package is NOT configured with:

"private": true

if it is intended for public publishing.

Report issues before modifying anything.
```

---

# Build the Package

Run the configured build command:

```bash
npm run build
```

Inspect the generated output.

---

# Verify the Distribution

## Cursor Prompt

```text
Inspect the generated dist directory.

Compare it against:

- package.json
- exports configuration
- main/module/type fields
- documented import examples

Verify that consumers will be able to:

1. import the package
2. access validateEnv
3. receive TypeScript declarations

Do not modify anything unless you find a concrete issue.

Do not publish.
```

---

## Package Naming

Before publishing, confirm that the final npm package name is appropriate.

You may use an unscoped package:

```text
smart-env-check
```

or a scoped package:

```text
@your-npm-username/smart-env-check
```

Make sure the final name is used consistently in:

- `package.json`;
- README installation examples;
- README imports;
- consumer tests.

---

## Next Step

**[[13 - Test With npm pack]]**