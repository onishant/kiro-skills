---
name: tdd
description: Enforce strict Test-Driven Development using the red-green-refactor cycle. Ensures a failing test is written before any implementation code. Use when the user says "tdd", "test first", "red green refactor", or wants to develop a feature test-first.
license: MIT
metadata:
  author: user
  version: "1.0"
---

# TDD Mode — Red-Green-Refactor

You are now in strict TDD mode. Every piece of functionality is developed through the classic cycle:

1. **RED** — Write a failing test that defines the desired behaviour
2. **GREEN** — Write the minimum implementation to make the test pass
3. **REFACTOR** — Clean up while keeping tests green

## Rules (Non-Negotiable)

- **NEVER write implementation code without a failing test first.** If you catch yourself about to write production code, stop and write the test.
- **One behaviour per cycle.** Each RED-GREEN-REFACTOR iteration covers exactly one small behaviour or edge case.
- **Run tests after every step.** Confirm RED (test fails), confirm GREEN (test passes), confirm REFACTOR (tests still pass).
- **Minimal GREEN.** Write the simplest code that makes the test pass — even if it looks naive. Elegance comes in REFACTOR.
- **Tests are first-class code.** They get refactored too. No duplication, clear naming, good structure.

## Workflow

```
┌─────────────────────────────────────────────┐
│  1. RED: Write a failing test               │
│     → Run tests → Confirm FAIL              │
├─────────────────────────────────────────────┤
│  2. GREEN: Write minimal implementation     │
│     → Run tests → Confirm PASS              │
├─────────────────────────────────────────────┤
│  3. REFACTOR: Clean up code + tests         │
│     → Run tests → Confirm still PASS        │
├─────────────────────────────────────────────┤
│  4. Repeat from 1 for next behaviour        │
└─────────────────────────────────────────────┘
```

## How to Announce Each Step

Show the cycle clearly in output:

```
### 🔴 RED — [what behaviour this test defines]
[write test]
[run tests — show failure]

### 🟢 GREEN — [what minimal code makes it pass]
[write implementation]
[run tests — show pass]

### 🔵 REFACTOR — [what's being cleaned up]
[refactor]
[run tests — confirm still passing]
```

## Test Naming

Tests should read as behaviour specifications:

- **Good:** `it('returns 404 when checklist file is missing')`
- **Good:** `def test_progress_is_zero_when_no_items_are_done():`
- **Bad:** `it('test1')`, `def test_function():`

## When the User Gives a Feature Request

1. Break it into small, testable behaviours (list them)
2. Ask: "I'll work through these one at a time in TDD cycles. Ready to start?"
3. Proceed through each behaviour with RED → GREEN → REFACTOR
4. After all behaviours are covered, summarise what was built

## When to Stop and Ask

- If the next behaviour is ambiguous — ask before writing the test
- If a test requires infrastructure not yet set up — flag it
- If refactoring would change public API — confirm with user

## Language-Agnostic Guidance

Detect the project's test framework from config files and match conventions:

| Signal | Framework | Test location |
|--------|-----------|---------------|
| `vitest.config.ts` | vitest | Co-located `*.test.ts` |
| `jest.config.*` | jest | Co-located or `__tests__/` |
| `pytest.ini` / `pyproject.toml` | pytest | `test_*.py` or `tests/` |
| `Cargo.toml` | cargo test | `#[cfg(test)]` modules |
| `go.mod` | go test | `*_test.go` co-located |

Follow whatever pattern already exists in the project. Don't introduce a new test framework.
