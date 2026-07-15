# Troubleshooting

This page collects common Advent of Code Lab problems, their likely causes, and the recommended fixes.

The goal is to keep diagnostics reproducible without exposing personal puzzle input.

## Fast diagnostic sequence

Run these commands from the repository root:

```powershell
dotnet --info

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

This sequence verifies:

1. the installed .NET SDK;
2. dependency restoration;
3. compilation of the complete solution;
4. all automated tests;
5. whitespace and line-ending problems.

## Input file was not found

Example:

```text
Puzzle input was not found:
...\Inputs\local\2015\day03.txt
```

The input provider reads files from the runtime `Inputs` directory.

Expected structure:

```text
Inputs/
├── demo/
│   └── 2015/
│       ├── day01.txt
│       ├── day02.txt
│       └── day03.txt
└── local/
    └── 2015/
        ├── day01.txt
        ├── day02.txt
        └── day03.txt
```

### Personal input

Create the missing file at the exact path displayed in the error message.

Personal inputs must remain private and must not be committed to Git.

### Demo input

If a demo file exists in the source tree but is missing from the build output:

1. verify that the filename uses the `dayXX.txt` format;
2. verify that the file is configured to copy to the output directory;
3. rebuild the solution;
4. inspect the runtime `Inputs/demo/{year}` directory.

See [[Input System]] for the complete input-loading design.

## The application works only from one directory

Puzzle input resolution must not depend on the current terminal directory.

Advent of Code Lab resolves the runtime input root from:

```csharp
AppContext.BaseDirectory
```

This allows the application to run from:

- the repository root;
- the CLI project directory;
- Visual Studio;
- the published or compiled output directory.

If execution depends on the current directory, check that no code uses:

```csharp
Directory.GetCurrentDirectory()
```

for locating puzzle inputs.

## A puzzle does not appear in the CLI menu

Puzzle implementations are discovered automatically through assembly scanning.

Check that the class:

1. implements `IPuzzle`;
2. is a concrete, non-abstract class;
3. is discoverable by the configured Scrutor scan;
4. belongs to the expected year assembly;
5. has valid metadata;
6. is not manually registered a second time.

Example:

```csharp
public sealed class Day04 : IPuzzle
{
    public PuzzleMetadata Metadata { get; } = new(
        id: new PuzzleId(2015, 4),
        title: "The Ideal Stocking Stuffer");

    public string SolvePartOne(string input)
    {
        // Implementation.
    }

    public string SolvePartTwo(string input)
    {
        // Implementation.
    }
}
```

The puzzle does not require a custom attribute or marker on every Day class.

See [[Dependency Injection and Puzzle Discovery]] for the discovery process.

## Duplicate puzzle identifier

Example:

```text
A puzzle with id '2015/Day 03' is already registered.
```

Every puzzle must have a unique `PuzzleId`.

Check for:

- two classes with the same year and day;
- accidental manual registration combined with assembly scanning;
- duplicated puzzle implementations;
- incorrect copied metadata.

The execution service rejects duplicate identifiers during construction so the application cannot start with an ambiguous puzzle collection.

## Dependency injection cannot resolve a service

Example:

```text
Unable to resolve service for type ...
```

Verify that the composition root registers:

- the application services;
- the input provider;
- year puzzle discovery;
- logging;
- the CLI dependencies.

Also verify that constructor dependencies use the same service contracts that were registered.

Do not construct application services manually when they are expected to be created by the service provider.

## Tests are red

First run the complete test suite:

```powershell
dotnet test AdventOfCodeLab.slnx
```

Then isolate the failing project:

```powershell
dotnet test tests/Aoc.Year2015.Tests/Aoc.Year2015.Tests.csproj
```

A specific test can be selected with:

```powershell
dotnet test `
    --filter "FullyQualifiedName~SolvePartOneWhenInputIsProvided"
```

When investigating a failure, compare:

- expected and actual values;
- exception type;
- exception parameter name;
- test input;
- test arrangement;
- operating-system-specific paths.

Test names use descriptive names without underscores:

```text
SolvePartTwoWhenDirectionsAreProvidedReturnsVisitedHouseCount
```

See [[Testing Strategy]] for the complete testing conventions.

## Tests pass locally but fail in CI

Common causes include:

- files that exist locally but were not committed;
- path comparisons that assume Windows separators;
- filename case differences;
- personal input dependencies;
- different line endings;
- missing demo-input copy configuration;
- SDK version differences;
- uncommitted generated scripts.

Remember that GitHub Actions runs on Ubuntu, where paths and filenames are case-sensitive.

Use `Path.Combine` and platform-independent path assertions instead of manually concatenating path separators.

## CI workflow is invalid

Typical errors include:

```text
'if' is already defined
Unexpected value 'uses'
Unexpected value 'with'
```

Each GitHub Actions step must begin with its own list item:

```yaml
- name: Generate CI summary
  if: always()
  shell: pwsh
  run: |
    # PowerShell commands

- name: Update pull request description
  if: github.event_name == 'pull_request'
  uses: actions/github-script@v9
  with:
    script: |
      // JavaScript
```

A step cannot contain two separate `if` properties, and `uses` cannot be added inside a `run` step.

See [[CI and Pull Request Automation]] for the complete pipeline.

## CI summary cannot find TRX files

Verify that the test step creates TRX reports:

```yaml
--logger trx
--results-directory "${{ runner.temp }}/test-results"
```

The summary script must read from the same directory.

If the test process fails before producing a TRX file, the summary should report the test-step failure without pretending that zero tests were executed successfully.

## PowerShell script has corrupted characters

Symptoms may include unexpected characters such as:

```text
вњ…
вќЊ
```

This usually indicates an encoding mismatch.

Recommended fixes:

1. save the script as UTF-8;
2. avoid copying text through tools that change encoding;
3. use plain ASCII status text if compatibility is more important than icons;
4. run the script locally before committing.

Example:

```powershell
& .\.github\scripts\Write-CiSummary.ps1 `
    -ResultsDirectory $resultsPath `
    -BuildOutcome success `
    -TestOutcome success `
    -OutputPath $reportPath
```

## PowerShell reports that `Raw` is not a valid parameter

The `-Raw` parameter belongs to `Get-Content`.

It is not a parameter of `Set-Content`.

Valid example:

```powershell
$content = Get-Content `
    -LiteralPath $reportPath `
    -Raw

Set-Content `
    -LiteralPath $reportPath `
    -Value $content
```

## JSON logs are difficult to read

Compact JSON logs intentionally store one event per line.

To format the latest log in PowerShell:

```powershell
$log = Get-ChildItem `
    -Path .\Logs `
    -Filter "aoc-*.json" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1

Get-Content $log.FullName |
    ForEach-Object {
        $_ |
            ConvertFrom-Json |
            ConvertTo-Json -Depth 10
    }
```

Do not insert manual newline or tab characters into the JSON log format. That would make machine processing and one-event-per-line reading less reliable.

See [[Structured Logging]] for logging architecture and event identifiers.

## The CLI shows only a generic error

Unexpected exceptions are intentionally hidden from the interactive interface:

```text
An unexpected error occurred. Check the Logs directory for details.
```

The CLI provides a safe user-facing message, while the structured log contains:

- exception type;
- exception message;
- stack trace;
- puzzle identifier;
- requested part;
- input kind;
- event identifier.

Inspect the latest JSON log to find the technical cause.

## Git reports trailing whitespace

Example:

```text
.github/workflows/ci.yml:46: trailing whitespace.
```

Run:

```powershell
git diff --check
```

Remove spaces from otherwise empty lines, save the file with a final newline, and run the command again.

An empty line must contain no spaces or tabs.

## Cancellation appears as an error

`Ctrl+C` cancellation is handled separately from application failures.

The execution service:

1. logs `ExecutionCancelled`;
2. rethrows `OperationCanceledException`;
3. allows the CLI menu to exit cleanly.

Do not convert expected cancellation into a generic failure.

## Information to collect when diagnosing a new problem

Collect:

- the command that was executed;
- the complete error message;
- the failing test name;
- the relevant stack trace;
- `dotnet --info`;
- operating system;
- current branch;
- `git status --short`;
- the latest structured log event.

Never include personal Advent of Code input in an issue, pull request, Wiki page, or log excerpt.
