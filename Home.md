# Build an NPM Package With Cursor AI

This Wiki contains the complete prompt library for building and publishing a TypeScript npm package with Cursor AI.

The project package is:

**smart-env-check**

It is a lightweight package for validating environment variables in Node.js applications.

## What You'll Build

The goal is to eventually support an API similar to:

```typescript
const env = validateEnv({
  DATABASE_URL: {
    type: "string",
    required: true,
  },

  PORT: {
    type: "number",
    default: 3000,
  },

  DEBUG: {
    type: "boolean",
    default: false,
  },
});
```

The package will validate environment variables, convert supported values to the correct types, apply defaults, and provide useful validation errors.

---

## Development Workflow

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
TESTING SPEC
 ↓
SECURITY
 ↓
IMPLEMENTATION PLAN
 ↓
CURSOR CONTEXT
 ↓
AI IMPLEMENTATION
 ↓
TEST
 ↓
TYPE CHECK
 ↓
LINT
 ↓
BUILD
 ↓
CODE REVIEW
 ↓
DOCUMENTATION
 ↓
PACKAGE REVIEW
 ↓
npm pack
 ↓
LOCAL CONSUMER TEST
 ↓
RELEASE CHECK
 ↓
npm publish
 ↓
FRESH INSTALL
 ↓
VERIFY
```

---

# Prompt Library

## Planning

1. **[[01 - Understand the Product]]**
2. **[[02 - Design the Public API]]**
3. **[[03 - Choose the Tech Stack]]**
4. **[[04 - Design the Architecture]]**
5. **[[05 - Define Testing]]**
6. **[[06 - Security Review]]**
7. **[[07 - Implementation Plan]]**

## Cursor Setup & Development

8. **[[08 - Cursor Rules]]**
9. **[[09 - Build With Cursor]]**
10. **[[10 - Review AI Code]]**

## Documentation & Publishing

11. **[[11 - Create README]]**
12. **[[12 - Prepare npm Package]]**
13. **[[13 - Test With npm pack]]**
14. **[[14 - Release Checklist]]**
15. **[[15 - Publish to npm]]**
16. **[[16 - Verify Published Package]]**

---

## How to Use These Prompts

Follow the Wiki pages in order.

Do **not** paste all the prompts into Cursor at once.

Each step produces context or artifacts that later prompts depend on.

After Cursor completes a step:

1. Review the output.
2. Check that it matches your requirements.
3. Fix incorrect decisions before continuing.
4. Run the required verification when applicable.
5. Continue to the next page.

> AI-generated output should be reviewed before it becomes project context.

---

## Core Principle

**AI writes the code. You engineer the software.**

The purpose of this workflow is not simply to generate an npm package quickly.

The purpose is to use AI while maintaining control over requirements, API design, architecture, testing, security, implementation, and publishing.

---

**Start here → [[01 - Understand the Product]]**
