---
name: code-style
description: Language-agnostic code style rules for writing, changing and reviewing code.
---

# Code style

Rules against the usual agent habits. When in doubt, write less.

## Principles

- Errors should never pass silently. An explicit failure is better than
  unknown behaviour: when code reaches a state it cannot handle correctly,
  stop there (raise, abort, panic) instead of carrying on. Don't catch an
  exception just to log or ignore it, and don't cover a failure with a
  fallback or a default value. Silence an error only on purpose, where the
  reason is evident.
- In the face of ambiguity, refuse the temptation to guess. When unsure
  what a value can be (its shape, whether it can be missing), find out
  from the code or the data instead of writing code that tolerates every
  possibility. Don't handle cases that cannot occur.
- There should be one obvious way to do it. Before writing a helper or
  introducing a pattern, look for what the project already uses for that
  job and use it. A second way to do the same thing costs every later
  reader. When the choice sets a convention and the project shows none, or
  several, ask the maintainer instead of picking: the way that looks
  obvious to you may not be theirs.
- Complex is better than complicated. Complexity belongs to the problem:
  a system with many interacting parts needs code that expresses them, and
  that is fine. Complication is what the code adds on its own:
  abstractions piled on abstractions, a layer of indirection, options,
  hooks or compatibility shims nobody asked for. Every piece of code
  should trace back to something the problem requires. Performance is such
  a requirement: faster code wins even when it is more complicated.
- Performance is part of the design, not a later pass. Weigh cost when
  choosing the algorithm, the data structure and the I/O pattern: those
  are expensive to change afterwards. "Optimise later" is no reason to
  write code you know is slow.

## Readability

- Prefer early returns and guard clauses over deep nesting.
- No magic numbers or strings; name them once.

## Comments

Unless the project states otherwise, comments and docstrings are useful
only when they convey non-trivial things. This applies to what you write;
leave existing comments alone. Thus:

- Never describe what the code does, narrate steps, or repeat a
  signature or its types.
- No banners, dividers, or history/changelog comments ("added for X");
  history belongs in git.

## Tests

Unless the project states otherwise, we don't target coverage (it's just a
number and says nothing about code quality) or add a test case for every
change. Thus:

- Don't test the language, the standard library, or third-party
  dependencies; their behaviour is taken for granted.
- Don't test identities: parametrizing a condition just to check that an
  `if` takes each branch restates the code and verifies nothing.
- Don't write several near-identical tests; merge them into one.
- Never shape production code around tests (test-only parameters, flags,
  branches or hooks); use mocks, overrides or patching from the test.
- Avoid tests that depend on timing; they are a source of flakiness.
- Prefer unit tests; e2e tests are costly to maintain and prone to
  flakiness.
