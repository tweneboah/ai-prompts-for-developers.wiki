# 16 — Verify the Published Package

The final test should use the package from the npm registry rather than your source directory or local tarball.

---

# Create a Clean Project

Create a fresh project outside the package repository.

```bash
mkdir npm-package-verification
cd npm-package-verification
npm init -y
```

---

# Install From NPM

For an unscoped package:

```bash
npm install smart-env-check
```

For a scoped package:

```bash
npm install @yourusername/smart-env-check
```

Use your actual published package name.

---

# Test the Public API

Import the package exactly as documented.

For example:

```javascript
import { validateEnv } from "smart-env-check";
```

Then verify the important public behavior.

Test:

- successful installation;
- package import;
- exported API;
- required variables;
- missing variables;
- numbers;
- booleans;
- defaults;
- error messages;
- TypeScript declarations;
- editor autocomplete where applicable.

---

# Final Distribution Flow

```text
SOURCE CODE
    ↓
TEST
    ↓
BUILD
    ↓
npm pack
    ↓
LOCAL CONSUMER TEST
    ↓
RELEASE CHECK
    ↓
npm publish
    ↓
npm REGISTRY
    ↓
FRESH INSTALL
    ↓
FINAL VERIFICATION
```

If the fresh installation behaves correctly, the release has been verified from the consumer's perspective.

---

# What's Next?

Publishing `1.0.0` is the beginning of the package lifecycle.

Future releases may include:

```text
PATCH
1.0.0 → 1.0.1

MINOR
1.0.0 → 1.1.0

MAJOR
1.0.0 → 2.0.0
```

Version changes should communicate the compatibility impact of a release.

Common npm version commands include:

```bash
npm version patch
```

```bash
npm version minor
```

```bash
npm version major
```

Do not increase versions automatically without understanding what changed.

---

# Complete

You have now taken the package through:

**Understand → Specify → Design → Plan → Build → Test → Review → Package → Publish → Verify**

The important principle throughout the process remains:

> **AI writes the code. You engineer the software.**