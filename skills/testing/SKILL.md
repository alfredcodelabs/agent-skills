---
name: testing
description: Choose tests before writing them and verify observable behavior against a project's contracts. Use when designing tests or validating a change, especially for business invariants, input boundaries, failure handling, migrations, and interactions between services.
---

# Choose tests and validate the change

Choose the simplest test that can demonstrate the guarantee affected by the change. Derive business rules and expected behavior from the user and the project's accepted contracts. The person or agent coordinating the work decides whether the evidence covers the change.

An agent that writes code and example tests can encode the same mistaken reading of the contract in both. Derive properties and relationships between cases from the contract, and use negative controls to check that important assertions catch the intended defect. Complement these checks with concrete examples and regressions.

## Define expected behavior independently

1. Before editing, identify the input or sequence, the required result or effect, and the source of that expectation. For a bug, reproduce the defect when practical.
2. Select a technique based on what the main example could miss. Look for a relevant counterexample when a boundary, business rule, or effect between services changes.
3. When practical, run the check against the defective version or an intentionally incorrect variant in an isolated copy. Confirm that the expected assertion fails and that it passes with the fix. If the negative control cannot run, record why. Infrastructure failures do not establish that the test catches the defect.

## Choose a technique

| Technique | When it helps | What to verify |
| --- | --- | --- |
| Examples and regressions | A specific scenario, known bug, or small set of alternatives | Check the expected result or effect. Include a relevant failure case when it affects the change. |
| Property-based testing | Many valid combinations of data, batches, or sequences share a stable rule | Generate inputs that honor the contract and check an independent invariant. Shrink failing cases to a minimal counterexample. |
| Malformed input testing | An input boundary, parser, or size limit accepts data that the contract can reject | Use synthetic inputs in an isolated environment to check controlled rejection and observable effects. |
| Differential testing | A refactor, migration, or replacement has a reference that preserves the intended semantics | Compare equivalent inputs and effects. Exclude the behavior the change intentionally corrects. |
| Metamorphic testing | Individual outputs are hard to enumerate, but the contract specifies how results should relate across runs | Transform the input and check the expected relationship. For example, splitting a batch preserves its records if the destination permits regrouping. |
| Targeted mutation | A test might pass even if an important rule breaks | Change one decision in an isolated copy, such as dropping the last record, and verify that the relevant assertion fails. |
| Fault injection | The change affects retries, batch processing, or coordination between services | Check the contract under relevant timeouts, partial responses, duplicates, or interruptions. |
| Integration testing | The change depends on routing, permissions, encryption, configuration, or another service | Verify actual effects in an authorized environment. A simulation cannot establish that deployed permissions or encryption work. |

Combine techniques when they contribute different evidence. Start with the existing test runner for property, mutation, and differential checks. When the existing tests cover the affected guarantees, keep them and explain what they cover. Use separate evaluations for agent behavior and product behavior.

## Properties and generators

- Identify the invariant and its source first. For example, splitting a batch preserves records and respects destination limits, or mixing identities in a workload keeps each identity's data isolated. The project's contract defines business rules for amounts and completion.
- Generate valid internal events that respect the producer's guarantees. Exercise arbitrary or malformed inputs at the boundary that can receive them. Avoid adding consumer checks solely to satisfy impossible fixtures.
- Use the contract or a small independent model to derive the expected result. Copying the implementation's algorithm into the test preserves its blind spots.
- For Node.js, use fast-check with the existing runner when available. If the project adopts it, add it as a development dependency. A table of variants can cover a small property. When fast-check is unavailable, use a table or a seeded generator in the existing runner and record that choice. Generated cases alone provide no evidence of coverage-guided exploration.
- Reset mocks and state between cases, including during shrinking. Isolate resources and identities and bound the number of calls before using an emulator. Keep generated inputs out of production.
- Limit input size, case count, and run time. Record the tested version, seed, replay path, options, and minimal synthetic counterexample. Keep credentials and sensitive real data out of the evidence.
- Reproduce the failure with the same configuration, preserve it as a regression, and rerun the property after the fix. Known seeds support regression testing, and new seeds broaden the exploration.

## Validate observable behavior

When the task requires evidence beyond unit tests, exercise the change through its interface in an isolated environment. Use the project's scenarios, fixtures, and platform guidance for environment-specific checks.

1. Record the input, expected observation and its source, environment, budget, and cleanup scope before execution.
2. Run a passing control and a negative control, such as a rejected request or a test against an incorrect variant. Exercise relevant boundaries in volume, ordering, duplicates, prior state, and dependency failures.
3. Verify the actual effect, such as a stored record, message, or object. Check that rejection and retries leave the appropriate state. A successful exit or response alone cannot show that the operation performed the required work.
4. Clean up only resources created for the exercise and authorized for removal. Obtain authorization before changing state in external systems.

## Independent behavior review

Use independent review when an important edge case may share the implementer's blind spot. When delegation is authorized, give the verifier the task, contracts, diff, permitted files or resources, test budget, expected deliverable, and stopping condition. Keep the implementer's conclusions and the expected findings out of that brief. Avoid concurrent edits to the same files or resources. If independent review is unavailable, perform a second pass from the contract and record who performed it.

- The implementer makes the smallest change that satisfies the contract and runs applicable regression tests.
- The verifier looks for a counterexample and reports the input, rule, expected and observed behavior, and reproduction steps.
- The coordinating agent confirms reproduction, decides whether the finding violates the contract, and checks the final state. Follow the project's review procedure for high-severity or critical findings.

The verifier may read the implementation. When evaluating the implementer with a held-out assessment, keep its fixtures, negative controls, and answer key out of the implementation brief.

## Decide what the evidence supports

Check the final version against the request and contract. Review business behavior and the code, configuration, permissions, encryption, error handling, and logging needed to deliver it. Check that properties exercise the actual guarantee and that generators include the cases that could falsify it. Reproduce findings and rerun affected checks after integration. Reuse verifiable results when repeating a full suite adds no evidence.

Use the project's reporting location. If it has none, use `reports/tasks/<tag>/`. Record the chosen technique and its rationale, commands, environment, tested version, the source of expectations, results from negative controls and the final version, who verified them, reproduction steps, and limits. When an interface changes, check updated expectations against the contract before changing fixtures or snapshots. Report **Pass**, **Fail**, or **Not observed** for each relevant check. Limit acceptance to guarantees the evidence actually demonstrates.

See [fast-check](https://fast-check.dev/docs/) and its [fuzzing documentation](https://fast-check.dev/docs/advanced/fuzzing/).
