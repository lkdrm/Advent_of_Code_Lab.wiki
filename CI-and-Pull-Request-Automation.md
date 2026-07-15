# CI and Pull Request Automation

Advent of Code Lab uses GitHub Actions to validate every change before it enters
`main`.

The workflow restores dependencies, builds the complete solution, runs all
tests, generates a Markdown report, and updates generated sections of the pull
request description.

## Pipeline overview

```mermaid
flowchart TD
    EVENT["Push or pull request"]
    CHECKOUT["Checkout repository"]
    SDK["Setup .NET SDK"]
    RESTORE["Restore dependencies"]
    BUILD["Build Release"]
    TEST["Run tests and create TRX"]
    SUMMARY["Generate CI summary"]
    PR["Update pull request description"]

    EVENT --> CHECKOUT
    CHECKOUT --> SDK
    SDK --> RESTORE
    RESTORE --> BUILD
    BUILD --> TEST
    TEST --> SUMMARY
    SUMMARY --> PR
```

The workflow is stored in:

```text
.github/workflows/ci.yml
```

## Workflow triggers

CI runs for:

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

This means:

- every pull request targeting `main` is validated;
- the merged result is validated again after it reaches `main`;
- feature-branch pushes without an open PR do not start this workflow.

## Job configuration

The workflow contains one job:

```yaml
jobs:
  build-and-test:
    name: Build and test
    runs-on: ubuntu-latest
    timeout-minutes: 10
```

| Setting | Value |
| --- | --- |
| Runner | `ubuntu-latest` |
| Job name | `Build and test` |
| Timeout | 10 minutes |
| Build configuration | Release |
| Required by branch protection | Yes |

Using a Linux runner helps reveal case-sensitive path problems that may remain
hidden on Windows.

## Repository checkout

```yaml
- name: Checkout repository
  uses: actions/checkout@v7
```

This downloads the commit being tested into the runner workspace.

For a pull request, GitHub validates the proposed change in the context of its
target branch.

## .NET SDK setup

```yaml
- name: Setup .NET SDK
  uses: actions/setup-dotnet@v5
  with:
    global-json-file: global.json
```

The workflow does not hardcode the SDK in two different places.

`global.json` is the source of truth for the required SDK version.

This keeps local development and CI aligned.

## Dependency restore

```yaml
- name: Restore dependencies
  run: dotnet restore AdventOfCodeLab.slnx
```

Restore downloads NuGet dependencies for the complete solution.

It runs as an explicit step so build and test can use:

```text
--no-restore
```

This prevents implicit repeated restore operations.

## Release build

```yaml
- name: Build solution
  id: build
  run: >
    dotnet build AdventOfCodeLab.slnx
    --configuration Release
    --no-restore
```

The step has an identifier:

```yaml
id: build
```

Later steps use:

```text
steps.build.outcome
```

to report whether the build passed, failed, was cancelled, or was skipped.

CI uses Release because it is closer to the configuration used for production
or published execution.

## Test execution

```yaml
- name: Run tests
  id: tests
  run: >
    dotnet test AdventOfCodeLab.slnx
    --configuration Release
    --no-build
    --verbosity normal
    --logger trx
    --results-directory "${{ runner.temp }}/test-results"
```

Important options:

| Option | Purpose |
| --- | --- |
| `--configuration Release` | Uses the already-built Release output |
| `--no-build` | Prevents another build |
| `--verbosity normal` | Keeps useful test output |
| `--logger trx` | Produces machine-readable VSTest result files |
| `--results-directory` | Stores temporary results outside the repository |

Each test project generates its own `.trx` file.

The current solution produces four TRX files because it contains four test
projects.

## Why TRX is used

Terminal output is designed for people and can change between SDK versions.

TRX contains structured counters:

```text
total
passed
failed
notExecuted
```

The summary script reads these values directly rather than parsing console text.

This provides a more stable source for automated reporting.

## CI summary generation

The summary step runs even if an earlier step failed:

```yaml
- name: Generate CI summary
  id: ci_summary
  if: always()
  shell: pwsh
```

`always()` is important because a failed build still needs a useful report.

The workflow passes step outcomes and result paths to:

```text
.github/scripts/Write-CiSummary.ps1
```

```powershell
$parameters = @{
    ResultsDirectory = "${{ runner.temp }}/test-results"
    BuildOutcome = "${{ steps.build.outcome }}"
    TestOutcome = "${{ steps.tests.outcome }}"
    OutputPath = "${{ runner.temp }}/ci-summary.md"
}

& ./.github/scripts/Write-CiSummary.ps1 @parameters
```

Splatting keeps the command readable and avoids a long sequence of positional
arguments.

## PowerShell report script

`Write-CiSummary.ps1`:

1. validates its parameters;
2. locates every `.trx` file recursively;
3. loads each file as XML;
4. extracts test counters;
5. aggregates all test projects;
6. formats build and test outcomes;
7. adds commit and workflow information;
8. writes a Markdown report;
9. appends it to GitHub Job Summary.

## Strict PowerShell behavior

The script enables:

```powershell
Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"
```

This prevents many silent PowerShell mistakes.

A missing variable, invalid XML, missing counter, or failed file operation stops
the script rather than producing a misleading successful report.

## TRX aggregation

The script finds result files:

```powershell
$trxFiles = @(
    Get-ChildItem `
        -Path $ResultsDirectory `
        -Filter "*.trx" `
        -File `
        -Recurse `
        -ErrorAction SilentlyContinue
)
```

If the test step reports success but no TRX files exist, the script fails:

```powershell
if ($TestOutcome -eq "success" -and $trxFiles.Count -eq 0)
{
    throw "The test step succeeded, but no TRX result files were found."
}
```

A successful test command without test evidence must not produce a green
summary.

## Namespace-independent XML query

TRX files contain XML namespaces.

The script uses `local-name()`:

```powershell
$counters = $trx.SelectSingleNode(
    "/*[local-name()='TestRun']" +
    "/*[local-name()='ResultSummary']" +
    "/*[local-name()='Counters']")
```

This finds the required nodes without hardcoding a particular namespace prefix.

## Aggregated counters

For each TRX file, the script adds:

```text
total
passed
failed
notExecuted
```

The final report contains:

```markdown
| Check | Result |
| --- | --- |
| Build | ✅ Passed |
| Tests | ✅ Passed |
| Test projects | 4 |
| Total | 105 |
| Passed | 105 |
| Failed | 0 |
| Skipped | 0 |
| Commit | `abcdef1` |
| Workflow | Open workflow |
```

The report reflects the tested commit, not a manually maintained number in the
README.

## Unicode handling

Status symbols are created from Unicode character codes:

```powershell
"$([char] 0x2705) Passed"
```

This avoids source-file encoding problems that previously produced corrupted
characters on Windows PowerShell.

The script supports:

```text
success
failure
cancelled
skipped
```

## GitHub Job Summary

When GitHub provides:

```text
GITHUB_STEP_SUMMARY
```

the script appends:

```markdown
## Automated CI verification
```

followed by the generated result table.

This makes the report visible directly on the workflow run summary page.

## Local report execution

The same report can be tested locally.

Create a clean temporary results directory:

```powershell
$resultsPath = Join-Path `
    $env:TEMP `
    "AocLabTestResults"

$reportPath = Join-Path `
    $env:TEMP `
    "AocLabCiReport.md"

Remove-Item `
    $resultsPath `
    -Recurse `
    -Force `
    -ErrorAction SilentlyContinue
```

Run the Release build and tests:

```powershell
dotnet build AdventOfCodeLab.slnx `
    --configuration Release

dotnet test AdventOfCodeLab.slnx `
    --configuration Release `
    --no-build `
    --logger trx `
    --results-directory $resultsPath
```

Generate the report:

```powershell
& .\.github\scripts\Write-CiSummary.ps1 `
    -ResultsDirectory $resultsPath `
    -BuildOutcome success `
    -TestOutcome success `
    -OutputPath $reportPath
```

Display it:

```powershell
Get-Content $reportPath
```

The old result directory is removed first so stale TRX files are not counted
twice.

## Pull request template

The repository template is stored at:

```text
.github/pull_request_template.md
```

It contains:

- manual summary;
- change type;
- puzzle details;
- Day-class checklist;
- unit-test checklist;
- global checklist;
- automated change summary;
- automated CI verification.

Human-authored sections remain editable.

Automation owns only explicitly marked sections.

## Generated-section markers

Change-summary markers:

```html
<!-- change-summary:start -->
<!-- change-summary:end -->
```

CI-result markers:

```html
<!-- ci-results:start -->
<!-- ci-results:end -->
```

The markers are an API contract between:

- the pull request template;
- GitHub Actions;
- the JavaScript updater.

They should not be removed or renamed without updating the script.

## Pull request updater

The updater is stored at:

```text
.github/scripts/update-pull-request-description.js
```

GitHub Actions loads it through:

```javascript
const updatePullRequestDescription =
    require("./.github/scripts/update-pull-request-description.js");
```

The workflow supplies:

```javascript
github
context
core
```

These objects provide GitHub API access, event context, and workflow logging.

## Automated change summary

The updater retrieves:

- pull request metadata;
- all commits in the pull request;
- changed-file count;
- additions;
- deletions.

It groups Conventional Commit subjects.

Supported types:

| Commit type | Generated section |
| --- | --- |
| `feat` | Features |
| `fix` | Fixes |
| `refactor` | Refactoring |
| `test` | Tests |
| `docs` | Documentation |
| `ci` | CI |
| `chore` | Maintenance |
| Other format | Other changes |

Examples:

```text
feat: export puzzle results to Markdown
```

```text
test(exporter): verify repeated writes are idempotent
```

```text
docs: document Markdown result files
```

The optional scope becomes bold text in the generated summary.

## Why Conventional Commits matter

A clear commit:

```text
refactor: register puzzles using assembly scanning
```

generates:

```markdown
### Refactoring

- Register puzzles using assembly scanning
```

An unclear commit:

```text
fix space
```

is placed under:

```text
Other changes
```

The commit remains valid, but the generated PR summary becomes less useful.

## Preserving manual PR content

The updater replaces only text between known markers.

Conceptually:

```javascript
replaceGeneratedSection(
    body,
    startMarker,
    endMarker,
    generatedContent);
```

It preserves:

- manual Summary;
- checked boxes;
- puzzle metadata;
- explanations;
- content outside generated markers.

If a marker is missing, the script writes a workflow warning instead of
rewriting the entire PR description.

## Avoiding unnecessary updates

Before calling GitHub, the script compares:

```text
updatedBody
```

with:

```text
originalBody
```

If they are identical, it reports:

```text
The pull request description is already up to date.
```

This avoids unnecessary API writes.

## Same-repository PR guard

The PR-description update runs only when:

```yaml
github.event_name == 'pull_request'
```

and:

```yaml
github.event.pull_request.head.repo.full_name ==
github.repository
```

Therefore:

- same-repository PRs receive automated description updates;
- fork PRs still run build and tests;
- fork PRs skip the write operation.

This protects the workflow from requesting write behavior for untrusted fork
branches.

## Workflow permissions

```yaml
permissions:
  contents: read
  pull-requests: write
```

The workflow can:

- read repository content;
- update the current pull request description.

It does not receive broad repository-write permissions.

## Branch protection

The `main` branch requires a pull request and a successful status check.

The intended workflow is:

```text
Create branch
    ↓
Implement related change
    ↓
Run local build and tests
    ↓
Commit and push
    ↓
Open pull request
    ↓
CI validates Release build and all tests
    ↓
Automated PR report is generated
    ↓
Merge only when green
```

CI provides evidence, while branch protection enforces the rule.

## Failure behavior

### Restore failure

Build and tests do not run successfully. The summary step still attempts to
report available outcomes.

### Build failure

The test step is normally skipped because it depends on the successful build.

The summary reports:

```text
Build: Failed
Tests: Skipped
```

### Test failure

TRX files are still available and include failed counters.

The report shows the number of failed tests.

### Summary failure

The build and test results remain visible in earlier workflow steps, but PR
reporting may not update.

### Missing markers

The updater emits a warning and preserves the PR body.

## Local validation checklist

Before pushing:

```powershell
dotnet build AdventOfCodeLab.slnx `
    --configuration Release

dotnet test AdventOfCodeLab.slnx `
    --configuration Release `
    --no-build

node --check `
    .github/scripts/update-pull-request-description.js

git diff --check
```

The checks verify:

- Release compilation;
- complete automated test suite;
- JavaScript syntax;
- trailing whitespace and conflict markers.

## Common workflow mistakes

### Invalid YAML indentation

Every step must be aligned under:

```yaml
steps:
```

Incorrect indentation can cause errors such as:

```text
Unexpected value 'uses'
Unexpected value 'with'
'if' is already defined
```

### Trailing whitespace

Check with:

```powershell
git diff --check
```

### Missing final newline

Text files should end with a newline so Git and command-line tools process them
consistently.

### Reusing stale TRX files locally

Delete the temporary results directory before generating a new report.

### Removing PR markers

The automation cannot safely find generated sections without markers.

### Parsing terminal test output

Use TRX counters instead of depending on human-readable output formatting.

### Merging before CI completes

A local green run is useful, but the protected branch requires the GitHub check.

## What CI does not do

The current workflow does not:

- deploy the CLI;
- publish release binaries;
- publish code coverage;
- commit generated files;
- execute personal puzzle inputs;
- expose secrets;
- merge pull requests automatically.

Its responsibility is validation and reporting.

## Planned improvements

Future CI work includes:

- collecting line and branch coverage;
- generating an HTML coverage report;
- uploading coverage as an artifact;
- displaying coverage metrics in GitHub Job Summary;
- initially keeping coverage informational rather than blocking.

## Related pages

- [Testing Strategy](Testing-Strategy)
- [Development Workflow](Development-Workflow)
- [Adding a New Puzzle](Adding-a-New-Puzzle)
- [Design Decisions](Design-Decisions)
- [Troubleshooting](Troubleshooting)