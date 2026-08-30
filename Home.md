# 📚 Complete Prompt Library

The pages below contain the **exact Cursor prompts used throughout the project**.

Follow them in order.

## 🧠 Planning

### 1. [[01 Understand the Product]]

Define the problem, target developers, requirements, non-goals, expected behavior, and scope of version 1.

**Output:** `docs/PRODUCT.md`

---

### 2. [[02 — Design the Public API]]

Design how developers will interact with the package before deciding how it will be implemented.

**Output:** `docs/API.md`

---

### 3. [[03 — Choose the Tech Stack]]

Choose the Node.js version, TypeScript configuration, build tooling, testing framework, linting, formatting, and package strategy.

**Output:** `docs/TECH-STACK.md`

---

### 4. [[04 — Design the Architecture]]

Define the internal package structure, responsibilities, exports, types, validation logic, and build output.

**Output:** `docs/ARCHITECTURE.md`

---

### 5. [[05 — Define Testing]]

Define what "working" means before Cursor writes the implementation.

**Output:** `docs/TESTING.md`

---

### 6. [[06 — Security Review]]

Identify security risks involving environment variables, secrets, dependencies, error messages, and npm publishing.

**Output:** `docs/SECURITY.md`

---

### 7. [[07 — Implementation Plan]]

Turn the specifications into small, verifiable implementation phases.

**Output:** `docs/IMPLEMENTATION-PLAN.md`

---

# 🤖 Cursor AI Development

### 8. [[08 — Cursor Rules]]

Create persistent project instructions that guide Cursor while working inside the repository.

---

### 9. [[09 — Build With Cursor]]

Start implementation.

Cursor works through the implementation plan **one controlled phase at a time**.

---

### 10. [[10 — Review AI Code]]

Perform a structured pre-release review of the AI-generated implementation.

---

# 📖 Documentation & Publishing

### 11. [[11 — Create the Package README]]

Create documentation based on the **actual implemented public API**.

---

### 12. [[12 — Prepare the NPM Package]]

Review `package.json`, exports, type declarations, build output, package metadata, and publishing configuration.

---

### 13. [[13 — Test With `npm pack`]]

Create the actual npm package artifact and install it inside another project before publishing.

---

### 14. [[14 — Release Checklist]]

Run the complete pre-release verification.