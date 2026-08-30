# 05 — Define Testing

Define what correct behavior means before implementation begins.

Tests should verify the public contract rather than locking the project into one internal implementation.

## Expected Output

```text
docs/TESTING.md
```

---

## Cursor Prompt

```text
Read:

@docs/PRODUCT.md
@docs/API.md
@docs/ARCHITECTURE.md

Do not implement the package.

We need a testing specification before implementation.

Define the behavior that automated tests must verify.

Include cases for:

- valid required strings
- missing required variables
- empty required variables
- valid number conversion
- invalid numbers
- valid true boolean values
- valid false boolean values
- invalid boolean values
- optional variables
- default values
- multiple validation failures
- useful error messages
- preservation of expected return types
- unexpected edge cases defined in PRODUCT.md

Separate:

- public behavior that MUST be tested
- internal implementation details that should NOT be coupled to tests

Create:

docs/TESTING.md

Include clear acceptance criteria.

Do not write the tests yet.
```

---

## What to Check

Make sure the testing specification covers both success and failure paths.

Most importantly, verify that the tests describe **observable package behavior** rather than the exact internal implementation.

---

## Next Step

**[[06 - Security Review]]**