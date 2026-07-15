# Development Workflow

This page defines the standard development process for Advent of Code Lab.

Every change should be understandable, testable, documented, and merged through a pull request with successful CI checks.

## Workflow overview

```mermaid
flowchart TD
    A[Update local main] --> B[Create a focused branch]
    B --> C[Implement one logical change]
    C --> D[Build and test locally]
    D --> E[Commit and push]
    E --> F[Open a pull request]
    F --> G[CI build and tests]
    G --> H{Checks pass?}
    H -- No --> C
    H -- Yes --> I[Review the final diff]
    I --> J[Merge into main]
    J --> K[Update local main]
```

## 1. Start from the latest `main`

Before beginning new work:

```powershell
git switch main
git pull --ff-only
git status --short
```

The working tree should be clean before creating a branch.

`--ff-only` prevents Git from creating an unexpected merge commit while updating the local branch.

## 2. Create a focused branch

Create one branch for one logical change:

```powershell
git switch -c feature/short-description
```

Recommended prefixes:

| Prefix | Purpose | Example |
| --- | --- | --- |
| `feature/` | New behavior or capability | `feature/day04` |
| `fix/` | Bug correction | `fix/input-path-resolution` |
| `test/` | Test-only improvement | `test/day03-edge-cases` |
| `docs/` | Documentation or Wiki work | `docs/wiki-workflow` |
| `refactor/` | Internal structure without intended behavior change | `refactor/puzzle-registration` |
| `chore/` | Tooling or repository maintenance | `chore/ci-reporting` |

A good branch name describes the outcome rather than a vague activity.

## 3. Keep the change focused

A branch should answer one clear question:

```text
What behavior, structure, test coverage, or documentation does this branch improve?
```

Avoid combining unrelated work such as:

- a new puzzle implementation;
- logging configuration changes;
- broad formatting changes;
- CI refactoring;
- unrelated documentation rewrites.

Focused pull requests are easier to review, test, explain, and revert.

## 4. Follow project conventions

### Puzzle implementation

Every puzzle Day class must:

- implement `IPuzzle`;
- expose valid `PuzzleMetadata`;
- provide Part One and Part Two implementations;
- validate input only when the puzzle contract requires it;
- remain independent from files, logging configuration, and the CLI;
- include XML documentation comments;
- avoid storing mutable execution state.

### Tests

Every completed puzzle must include unit tests for:

- official or representative examples;
- Part One;
- Part Two;
- meaningful edge cases;
- the input-validation behavior selected for that puzzle.

Test names are descriptive and contain no underscores:

```text
SolvePartTwoWhenDirectionsAreProvidedReturnsVisitedHouseCount
```

Tests follow Arrange, Act, and Assert where those phases improve readability.

### Documentation

Update documentation when a change affects:

- public behavior;
- project structure;
- development commands;
- architecture;
- DI registration;
- input conventions;
- logging;
- CI or pull-request behavior.

Repository documentation and Wiki documentation have different responsibilities:

- repository Markdown stays close to versioned code and contribution rules;
- the Wiki explains architecture, learning topics, and longer operational guides.

## 5. Do not commit private or generated files

Before staging changes, inspect:

```powershell
git status --short
```

Do not commit:

- personal Advent of Code input;
- local result exports;
- structured runtime logs;
- `bin` or `obj` directories;
- IDE-specific temporary files;
- test-result directories unless intentionally required;
- secrets, tokens, or machine-specific paths.

Personal input belongs under the ignored `Inputs/local` structure.

Future personal Markdown results belong under the ignored `Results/local` structure.

## 6. Build and test locally

Run the same essential stages used by CI:

```powershell
dotnet restore AdventOfCodeLab.slnx

dotnet build AdventOfCodeLab.slnx `
    --configuration Release `
    --no-restore

dotnet test AdventOfCodeLab.slnx `
    --configuration Release `
    --no-build `
    --verbosity normal

git diff --check
```

Do not open a pull request while known tests are failing.

If a test is intentionally changed, the pull request should explain the behavior change that made the previous expectation invalid.

## 7. Review the local diff

Inspect both unstaged and staged changes:

```powershell
git diff
git diff --staged
git status --short
```

Verify that the diff contains:

- only the intended files;
- no personal input;
- no debug code;
- no accidental whitespace changes;
- no unexplained generated content;
- no unrelated refactoring.

## 8. Create an intentional commit

Stage only the relevant files:

```powershell
git add path/to/file1 path/to/file2
```

Create a concise commit message:

```powershell
git commit -m "feat: add 2015 Day 04 puzzle"
```

Recommended commit prefixes:

| Prefix | Meaning |
| --- | --- |
| `feat:` | New user-visible behavior |
| `fix:` | Bug fix |
| `test:` | Test changes |
| `docs:` | Documentation changes |
| `refactor:` | Internal restructuring |
| `chore:` | Maintenance and tooling |
| `ci:` | CI workflow changes |

The message should describe the completed result, not the editing activity.

Good:

```text
feat: add automatic puzzle discovery
```

Avoid:

```text
changes
fix stuff
update files
```

One pull request may contain multiple commits while work is in progress, but the final history should remain understandable.

## 9. Push the branch

```powershell
git push -u origin feature/short-description
```

The upstream configuration allows later pushes with:

```powershell
git push
```

Force pushes should not be used for ordinary project work.

## 10. Open a pull request

Open a pull request from the feature branch into `main`.

Complete the human-authored sections of the pull-request template:

- summary;
- year;
- day;
- puzzle title;
- type of change;
- implementation checklist;
- unit-test checklist;
- global project checklist;
- documentation notes.

Use `N/A` when year, day, or puzzle title does not apply to an infrastructure or documentation change.

Do not manually rewrite sections marked as automated. GitHub Actions owns the generated change summary and CI verification report.

## 11. Understand the automated PR sections

The workflow generates two types of information.

### Automated change summary

The pull-request updater summarizes:

- commit subjects;
- change categories;
- number of commits;
- changed files;
- additions;
- deletions.

### Automated CI verification

The CI report records:

- build outcome;
- test outcome;
- number of test projects;
- total tests;
- passed tests;
- failed tests;
- skipped tests;
- tested commit;
- workflow link.

Generated sections provide evidence, but they do not replace the author's explanation of why the change exists.

See [[CI and Pull Request Automation]] for the workflow implementation.

## 12. Respond to a failed CI run

When CI is red:

1. open the failed workflow;
2. identify the first meaningful error;
3. reproduce it locally where possible;
4. correct the implementation, tests, script, or workflow;
5. run the complete local verification again;
6. commit and push the fix;
7. wait for the new CI run.

Do not merge because a failure appears unrelated without first understanding its cause.

Use [[Troubleshooting]] for common build, test, TRX, PowerShell, path, and workflow failures.

## 13. Review before merge

Before merging, verify:

- the pull-request summary matches the final implementation;
- all intended files are present;
- no private files are present;
- XML comments are included where required;
- tests cover the changed behavior;
- documentation is current;
- the branch is up to date when required;
- all required status checks are green;
- all review conversations are resolved.

The branch protection rules prevent merging until the required conditions are satisfied.

## 14. Merge into `main`

Use one of the merge methods allowed by the repository configuration.

For a small focused pull request, squash merge is usually a clean choice because it records the feature as one logical change on `main`.

Do not bypass required checks merely to complete a merge faster.

## 15. Update the local repository after merge

After the pull request is merged:

```powershell
git switch main
git pull --ff-only
git branch -d feature/short-description
git fetch --prune
```

Delete the remote branch through GitHub when it is no longer needed.

Branch cleanup removes obsolete references; it does not delete code already merged into `main`.

## Pull-request checklist

- [ ] The branch was created from the latest `main`.
- [ ] The branch contains one focused change.
- [ ] Project conventions are followed.
- [ ] XML comments are present where required.
- [ ] Test names contain no underscores.
- [ ] Relevant unit tests were added or updated.
- [ ] The complete solution builds locally.
- [ ] All tests pass locally.
- [ ] `git diff --check` is clean.
- [ ] No personal input, logs, or generated local results are included.
- [ ] Documentation reflects the final behavior.
- [ ] The pull-request template is completed.
- [ ] Automated PR sections were left under workflow control.
- [ ] Required CI checks are green.
- [ ] The final diff was reviewed before merge.

## Related pages

- [[Getting Started]] — clone, build, test, and run the project.
- [[Adding a New Puzzle]] — implement a new Advent of Code day.
- [[Testing Strategy]] — test organization and conventions.
- [[CI and Pull Request Automation]] — automated verification and PR reporting.
- [[Design Decisions]] — reasons behind the project workflow and architecture.
- [[Troubleshooting]] — common development and CI failures.
