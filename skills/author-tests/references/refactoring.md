# Refactoring a test suite

## Planning

1. Analyze the `tests/` directory structure.
2. Identify duplication and consolidation opportunities (the structuring patterns in
   [test-model.md](test-model.md#patterns)).
3. Create `.agents/tasks/REFACTOR_TESTS.md` with prioritized items, from the template below.
4. Do not execute: report the plan and how to proceed.

## Executing

1. Check for `.agents/tasks/REFACTOR_TESTS.md`.
2. If it is missing, do the Planning steps above and stop: report the plan, don't execute it
   (charter §1: never block on a question nobody can answer).
3. Execute only the highest-priority unchecked item.
4. Run the gate as SKILL.md Phase 6 says, once the suite is green.
5. Mark the item complete with the date.
6. Report completion and the next item.

## Porting tests between languages

A port that builds and passes can still assert less than the original. KCL models apply their
defaults when a schema is constructed, so the generated test contains values the author never
typed: a managed resource's `managementPolicies: ["*"]`, an `E2ETest`'s `cleanupTimeoutSeconds`
and `setupTimeoutSeconds` (`600`) and `crossplane.state` (`Running`). Go models have a pointer
field with `omitempty` for every attribute, so an unset field is left out of the generated
test: the default is neither an input nor an assertion any more. For KCL to Go:

1. List the defaults of each schema the KCL test constructs (managed resources, the XR, the
   test objects), in the generated models the project's `.up/kcl/models` holds (run
   `up project build` first). Skip the `apiVersion` and `kind` lines: a typed Go model sets those
   from constants.

   ```bash
   awk '/^schema /{s=$2; sub(/[(:].*/, "", s)} /^ +[A-Za-z0-9_]+\??: .+ = /{sub(/^ +/, ""); print s ": " $0}' \
     .up/kcl/models/<group>/<version>/<kind>.k
   ```

2. Set each one in the Go test: in the input (the XR or `E2ETest` it builds) and in every
   expectation of that kind the KCL test carried. Keep what the KCL test asserted: a value the
   render doesn't keep for the function's language
   (`control-plane-project-charter/references/charter/v2-resources.md`) is not one to assert.
3. Prove the port: change a defaulted field in the function's output (for example
   `managementPolicies: ["Observe"]`), run the ported test, and see it fail on that field;
   a port that stays green is still the literal one. Revert the change.

Keep the KCL tests until the mutation has failed the Go ones too, then delete them.

## Plan template

Create at `.agents/tasks/REFACTOR_TESTS.md`:

```markdown
# Test Refactoring Plan

Last updated: YYYY-MM-DD

## High Priority

- [ ] **P1: [Title]** - [Description] (reduces [metric] by [amount])
- [ ] **P2: [Title]** - [Description]

## Medium Priority

- [ ] **P3: [Title]** - [Description]
- [ ] **P4: [Title]** - [Description]

## Low Priority

- [ ] **P5: [Title]** - [Description]

## Completed

- [x] **P0: Initial analysis** - Identified refactoring opportunities (YYYY-MM-DD)
```
