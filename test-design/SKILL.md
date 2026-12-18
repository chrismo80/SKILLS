---
name: test-design
description: Use whenever tests are being written, restructured, or reviewed.
---

# Test Design

Design every test as an executable specification of one behavior. Focus failure points on root causes through precise assertions, clear intent, and realistic execution contexts.

1. **One behavior per test**: Group related assertions and scenario variants in one method. Avoid splitting per assertion, as capturing cohesive behavior matters more than mechanical separation.
2. **Exact assertions**: Prefer strict, specific assertions over weak stand-ins (e.g., exact count/payload vs. `not empty`), ensuring tests fail if unexpected state or missing elements occur.
3. **Optimize setup without coupling**: Reuse costly arrangement code across variants within the same test, but isolate/reset mutated state so assertions remain independent.
4. **Pragmatic abstraction**: Extract repeated setup into helpers to enhance top-to-bottom readability, but keep single-use logic inline to prevent over-abstraction.
5. **Composition over inheritance**: Share test context via explicit, lightweight harnesses inside the test. Limit base classes to heavy, global infrastructure to keep setup visible.
6. **Match boundary wiring**: Resolve integration tests via real DI to validate wiring; use direct construction with strict doubles for unit tests to avoid infrastructure overhead.
7. **Strict test doubles**: Fail tests on any unexpected call or interaction, preventing silent regressions and hidden side effects.
8. **Follow local conventions**: Mirror existing project naming, structure, and assertion styles to maintain codebases that are easy to reason about.
9. **Test observable behavior**: Assert only on outputs and side effects—never internal implementation details—so code can be refactored without breaking tests.
10. **Self-diagnosing assertions**: Include short failure messages explaining expected outcome and reason, converting stack traces into direct diagnoses.