# Build an NPM Package With Cursor AI

Welcome to the complete prompt library for building and publishing a real **TypeScript npm package using Cursor AI**.

In this project, we will build:

## 📦 smart-env-check

A lightweight TypeScript package for validating environment variables in Node.js applications.

The goal is not to simply ask AI:

> "Build me an npm package."

Instead, we'll use Cursor AI as part of a complete software development workflow.

---

## 🚀 What You'll Learn

We'll take the project from an empty folder all the way to a published npm package.

```text
IDEA
 ↓
UNDERSTAND
 ↓
PRODUCT SPEC
 ↓
PUBLIC API
 ↓
TECH STACK
 ↓
ARCHITECTURE
 ↓
TESTING
 ↓
SECURITY
 ↓
IMPLEMENTATION PLAN
 ↓
CURSOR RULES
 ↓
BUILD WITH AI
 ↓
TEST
 ↓
REVIEW
 ↓
DOCUMENT
 ↓
PACKAGE
 ↓
PUBLISH
 ↓
VERIFY
```

---

# 📚 Complete Prompt Library

The pages below contain the **exact Cursor prompts used throughout the project**.

Follow them in order.

## 🧠 Planning

### 1. [[01 - Understand the Product]]

Define the problem, target developers, requirements, non-goals, expected behavior, and scope of version 1.

**Output:** `docs/PRODUCT.md`

---

### 2. [[02 - Design the Public API]]

Design how developers will interact with the package before deciding how it will be implemented.

**Output:** `docs/API.md`

---

### 3. [[03 - Choose the Tech Stack]]

Choose the Node.js version, TypeScript configuration, build tooling, testing framework, linting, formatting, and package strategy.

**Output:** `docs/TECH-STACK.md`

---

### 4. [[04 - Design the Architecture]]

Define the internal package structure, responsibilities, exports, types, validation logic, and build output.

**Output:** `docs/ARCHITECTURE.md`

---

### 5. [[05 - Define Testing]]

Define what "working" means before Cursor writes the implementation.

**Output:** `docs/TESTING.md`

---

### 6. [[06 - Security Review]]

Identify security risks involving environment variables, secrets, dependencies, error messages, and npm publishing.

**Output:** `docs/SECURITY.md`

---

### 7. [[07 - Implementation Plan]]

Turn the specifications into small, verifiable implementation phases.

**Output:** `docs/IMPLEMENTATION-PLAN.md`

---

# 🤖 Cursor AI Development

### 8. [[08 - Cursor Rules]]

Create persistent project instructions that guide Cursor while working inside the repository.

---

### 9. [[09 - Build With Cursor]]

Start implementation.

Cursor works through the implementation plan **one controlled phase at a time**.

---

### 10. [[10 - Review AI Code]]

Perform a structured pre-release review of the AI-generated implementation.

Check correctness, security, TypeScript, tests, dependencies, exports, and package compatibility.

---

# 📖 Documentation & Publishing

### 11. [[11 - Create README]]

Create documentation based on the **actual implemented public API**.

---

### 12. [[12 - Prepare npm Package]]

Review `package.json`, exports, type declarations, build output, package metadata, and publishing configuration.

---

### 13. [[13 - Test With npm pack]]

Create the actual npm package artifact and install it inside another project before publishing.

```bash
npm pack --dry-run
npm pack
```

---

### 14. [[14 - Release Checklist]]

Run a complete pre-release verification covering:

- Product requirements
- Public API
- Tests
- Type checking
- Linting
- Build
- Security
- Package contents
- Documentation
- Consumer testing

---

### 15. [[15 - Publish to npm]]

Authenticate with npm and publish the verified package.

```bash
npm login
npm whoami
npm publish
```

For a public scoped package:

```bash
npm publish --access public
```

---

### 16. [[16 - Verify Published Package]]

Create a completely fresh project and install the package from the real npm registry.

```bash
npm install smart-env-check
```

Then verify that the package works from a real consumer's perspective.

---

# 🛠️ How to Use This Wiki

Do **not** copy all the prompts into Cursor at once.

Follow the pages sequentially:

**Step 1 → Step 2 → Step 3 → ... → Step 16**

Each stage creates information that later stages depend on.

After Cursor completes a step:

1. Review the generated output.
2. Check it against the requirements.
3. Correct bad or unnecessary decisions.
4. Run verification when required.
5. Only then continue to the next step.

---

## ⚠️ Important

AI-generated output should never automatically become an approved engineering decision.

Cursor can help us:

- analyze requirements;
- design APIs;
- create implementation plans;
- write TypeScript;
- generate tests;
- debug failures;
- review code;
- create documentation;
- run development commands.

But the developer remains responsible for the software.

---

# 💡 The Core Principle

> **AI writes the code. You engineer the software.**

We're not using Cursor simply to generate as much code as possible.

We're using AI to make software development faster while maintaining control over:

**Requirements → API → Architecture → Security → Testing → Implementation → Verification → Release**

---

## 🚀 Start Building

Ready?

Begin with:

# 👉 [[01 - Understand the Product]]

Define what you're building **before asking AI to build it**.
