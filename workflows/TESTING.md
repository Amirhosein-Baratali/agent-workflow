# Testing and Verification Workflow

Verification is risk-based. The goal is fast, trustworthy feedback, not maximum command count.

## Select the Gate

Before writing or editing any test, read the project's test rules (linked from the profile), even
for a small fix. Skipping them has produced wrong test names and a hand-written fake in a project
that uses a mocking library.

Keep tests few: adjust or extend an existing test before adding one, and write one focused test per
behavior change.

Do not run long builds unasked (release assembly, full webpack bundles, broad all-module gates).
Give the user the command and say what to check in its output.

1. Map each acceptance criterion and regression risk to evidence.
2. Prefer the smallest deterministic test closest to changed behavior.
3. Add integration/UI/device/build checks only for boundaries they uniquely validate.
4. Use existing project test infrastructure, fixtures, and conventions.
5. Tie evidence to the current revision/worktree and exact task/filter. If source or HEAD changes
   afterward, rerun affected checks before reusing the earlier green result.
6. For shared model/component changes, include directly affected module suites in completion
   checks; a passing class or filtered run is not a module-wide result. After a focused fix,
   rerun its containing suite and the required affected-module gate.

Typical widening order:

```text
targeted unit test
  -> affected module tests/compile
  -> relevant static analysis
  -> integration/UI/platform check
  -> broad project gate only when risk justifies it
```

## Run the Change

For a user-visible or flow change, identify the exact manual steps and expected results.
Runtime verification follows the controller's explicit-request gate. Otherwise use the smallest
focused automated check justified by the change and disclose that the UI was not run.
Do not repeat full app builds, all-platform compiles, or broad suites by default; widen only for
a concrete uncovered risk, a failure, or an explicit user request.

## Quality Rules

- Test observable behavior, not private implementation detail.
- Take expected values from an independent source (the spec, a worked example, a known literal).
  A value recomputed the way the code computes it always agrees, so that test can never fail.
  Never read it from the code under test or an object it built (for example a navigation target
  taken from `payment.getReceiptNavigation()`); write the literal value.
- Cover the main success path and material error, boundary, cancellation, or regression cases.
- For an invariant or round trip (encode then decode, an idempotent retry), prefer one property test
  when the project has a property-testing library. For a migration or rewrite, run the old and new
  code on the same inputs and compare the outputs.
- Keep tests deterministic; control time, dispatchers, randomness, network, and persistence.
- Do not use real time, sleeps, real network, uncontrolled randomness, shared mutable state, or
  test-order dependency.
- Prefer the project's established fake/mock policy. Do not introduce a competing test style.
- The project's test rules win over the old style of the file you add a test to. When that file
  hand-writes setup the project's base spec or helpers provide (dispatcher, `Main`, DI start/stop),
  move the whole file to them in the same change, since a base class applies per file; keep the
  existing scenarios and assertions unchanged, and name the move in the plan. Example: a ViewModel
  test on plain `FunSpec` with `startKoin` moves to `BaseKoinVmFunSpec`, `loadKoinModules`,
  `runUnitTest`, and `drainCoroutines`.
- A flaky, skipped, or silently ignored test is not verification. Find a flaky test's cause or
  report it; a rerun that happens to pass proves nothing.
- Opt-in configuration (obfuscation rules, include/exclude patterns, CI filters) can silently match
  nothing. Verify it in the produced artifact or its reports, not only by reading the config.

## Failure Handling

When a check fails:

- determine whether the failure is caused by the change, pre-existing, or environmental;
- fix in-scope regressions;
- do not change unrelated production behavior just to obtain green output;
- report the exact command and concise relevant failure.

Record what was run, pass/fail, and what was not run. Never say "all tests pass" unless the stated
test scope actually ran and passed.

Read counts from the test reports and distinguish executed, cached, and `UP-TO-DATE` tasks when
reporting results. An existing `xtest`/skip remains a coverage gap, not a pass. Keep compilation,
tests, static analysis, and visual checks distinct; claim only the checks actually performed.
A green task covers only the sources it reads: before calling a compile or static-analysis run
clean, confirm its source sets include every changed file, test sources included, and run the
missing task or name the gap.
