# 13 — Test With `npm pack`

Do not make the npm registry your first consumer test.

First inspect and test the package artifact locally.

---

## Preview Package Contents

Run:

```bash
npm pack --dry-run
```

Inspect the files npm intends to include.

Look for files that should not be published, especially:

```text
.env
.env.local
credentials.json
private keys
internal notes
temporary files
test credentials
```

---

## Create the Package Artifact

Run:

```bash
npm pack
```

This should produce a `.tgz` archive similar to:

```text
smart-env-check-1.0.0.tgz
```

---

# Test It From Another Project

Create a clean project outside the package repository:

```bash
mkdir smart-env-check-test
cd smart-env-check-test
npm init -y
```

Install the generated tarball:

```bash
npm install ../smart-env-check/smart-env-check-1.0.0.tgz
```

Adjust the path and filename to match your project.

---

## Consumer Tests

Test the package as an external developer would.

Verify:

- package import works;
- `validateEnv` is exported;
- required strings work;
- missing variables fail correctly;
- number conversion works;
- invalid numbers fail;
- boolean conversion works;
- invalid booleans fail;
- defaults work;
- errors do not leak secrets;
- TypeScript declarations are available.

This stage can reveal problems that internal unit tests miss, including:

```text
BROKEN EXPORTS
MISSING BUILD FILES
MISSING TYPES
WRONG MODULE FORMAT
INCORRECT PACKAGE METADATA
```

---

## Next Step

**[[14 - Release Checklist]]**