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

## Porting KCL tests to Go

A port that builds and passes can still assert less than the original. A KCL model puts its
defaults into every block the test constructs, so the generated test has values nobody typed: a
managed resource's `managementPolicies: ["*"]`, an `E2ETest`'s `cleanupTimeoutSeconds` and
`setupTimeoutSeconds` (`600`) and `crossplane.state` (`Running`). A Go model leaves out every field
you don't set, `apiVersion` and `kind` included. The run itself hardly changes: with `xrdPath` the
render applies the XRD's defaults to the XR, and `up` uses 600 for the two timeouts. What gets lost
is the assertion.

`up` evaluates only what a test program prints, so compare what the two print:

1. Port the test while the function is unchanged. Keep the KCL test, and the names and the order of
   the tests and of the resources in them.
2. Run this from the project root, after `up project build`, with the two test directories filled
   in. The image is the one `up` runs KCL tests in: `v0.12.8` with up v0.56.0; after a run of a KCL
   test, `docker images xpkg.upbound.io/upbound/kcl` lists yours. It also reprints the Go output, so
   that quoting and key order don't show up as differences. It needs to write to the project: kcl
   completes the `kcl.mod.lock` that `up test generate` wrote in the KCL test's directory.

   ```bash
   K=tests/test-<kcl> G=tests/test-<go>
   mkdir -p _output/port
   printf '%s\n' 'import file' 'import yaml' \
     'items = yaml.decode(file.read("/project/_output/port/go-raw.yaml")).items' > _output/port/go.k
   kcl_items() {
     docker run --rm -v "$PWD:/project" -w "/project/$1" \
       xpkg.upbound.io/upbound/kcl:v0.12.8 kcl run "$2" --sort_keys -S items
   }
   (cd "$G" && go mod tidy && go run .) > _output/port/go-raw.yaml &&
     kcl_items "$K" . > _output/port/kcl.yaml && [ -s _output/port/kcl.yaml ] &&
     kcl_items _output/port go.k > _output/port/go.yaml &&
     diff _output/port/kcl.yaml _output/port/go.yaml && echo identical
   ```

   If it ends with neither a diff nor `identical`, a program failed, and its error is above: kcl can
   print an error and still exit 0, which is why the block checks for an empty `kcl.yaml`.

   The output of an `E2ETest` that reads `UP_*` variables carries the credential. Give both programs
   the same dummy, never the real value: `UP_<NAME>=x go run .` and `docker run -e UP_<NAME>=x …`.
3. Set each `<` line (only the KCL test has it) in the Go test, and remove each `>` line, until it
   prints `identical`. Add no default that the diff doesn't show: the KCL test doesn't have it
   either. A whole float prints as `1.0` from KCL and as `1` from Go: the same number, leave it.
4. Run the Go test, then delete the KCL one. `identical` is the proof: both tests pass and fail on
   the same renders, also where the KCL test leaves a default out. If you keep a difference on
   purpose, change a field the KCL test asserts in the function's output, run both, and see the Go
   test fail where the KCL test fails; then revert the change.

Port the function to Go after its tests, not before. A Go function's render doesn't carry the model
defaults (`control-plane-project-charter/references/charter/v2-resources.md`, "What the CRD defaults
do to a render"), so an expectation with `managementPolicies: ["*"]` then fails in either test
language: remove the default from the expectations in that change, unless the function sets it.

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
