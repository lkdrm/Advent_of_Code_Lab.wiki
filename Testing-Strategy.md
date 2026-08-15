# Testing Strategy

Advent of Code Lab treats automated tests as part of every completed feature.

Tests verify puzzle answers, model invariants, application orchestration,
file-system behavior, and dependency-injection conventions.

## Current baseline

| Metric | Value |
| --- | --- |
| Test framework | xUnit |
| Test projects | 4 |
| Automated tests | 132 |
| Failed tests | 0 |
| CI requirement | All tests must pass |

The test count will grow as new puzzles and application features are added.

A green test suite is required before merging into `main`.

## Test-project responsibilities

| Test project | Responsibility |
| --- | --- |
| `Aoc.Abstractions.Tests` | Shared identifiers, metadata, enums, and contract invariants |
| `Aoc.Application.Tests` | Execution orchestration, result models, validation, cancellation, and behavior |
| `Aoc.Infrastructure.Tests` | File input loading, root-path resolution, and Markdown result persistence |
| `Aoc.Year2015.Tests` | Puzzle algorithms and automatic DI registration conventions |

Tests follow the same boundaries as production projects.

## Testing layers

```mermaid
flowchart TD
    CI["GitHub Actions"]
    YEAR["Puzzle algorithm tests"]
    APP["Application behavior tests"]
    INFRA["Infrastructure tests"]
    ABS["Contract and model tests"]

    CI --> YEAR
    CI --> APP
    CI --> INFRA
    CI --> ABS
```

The complete solution is validated together, while each test project focuses on
one architectural responsibility.

## Test naming convention

Test names describe:

```text
Method + condition + expected result
```

Examples:

```csharp
SolvePartOneWhenInputIsNullThrowsArgumentNullException
```

```csharp
ExecuteAsyncWhenBothPartsAreSelectedExecutesBothPartsAndLoadsInputOnce
```

```csharp
GetInputAsyncWhenDemoInputExistsReturnsFileContent
```

```csharp
ConstructorWhenPartResultsContainDuplicatesThrowsArgumentException
```

Puzzle tests may use a shorter form when the condition is already clear:

```csharp
SolvePartOneReturnsExpectedFinalFloor
```

Test names must not contain underscores.

Avoid:

```csharp
SolvePartTwo_WhenDirectionsAreProvided_ReturnsVisitedHouseCount
```

Use:

```csharp
SolvePartTwoWhenDirectionsAreProvidedReturnsVisitedHouseCount
```

This is a deliberate repository convention.

## XML documentation

Every test class and public test method includes XML documentation.

Class example:

```csharp
/// <summary>
/// Contains automated checks for Advent of Code 2015, Day 01.
/// </summary>
public sealed class Day01Tests
```

Test example:

```csharp
/// <summary>
/// Verifies that Part Two returns the first one-based position
/// where Santa enters the basement.
/// </summary>
[Theory]
public void SolvePartTwoReturnsFirstBasementPosition(...)
```

XML documentation explains the behavioral intent, while the test body shows how
that behavior is verified.

## Arrange, Act, Assert

Tests follow the AAA structure.

```csharp
[Fact]
public void ConstructorWhenMetadataIsNullThrowsArgumentNullException()
{
    // Arrange.
    PuzzleMetadata metadata = null!;

    // Act.
    var exception = Assert.Throws<ArgumentNullException>(
        () => new PuzzleRunResult(
            puzzleMetadata: metadata,
            inputKind: PuzzleInputKind.Demo,
            partResults: [_partOneResult]));

    // Assert.
    Assert.Equal("puzzleMetadata", exception.ParamName);
}
```

The sections have distinct purposes:

| Section | Purpose |
| --- | --- |
| Arrange | Prepare inputs, dependencies, and expected values |
| Act | Execute the behavior under test |
| Assert | Verify result, state, calls, or exception |

If no explicit setup is necessary, the test may begin with `Act`.

## Facts and theories

Use `[Fact]` for one specific scenario:

```csharp
[Fact]
public void SolvePartOneWhenInputIsNullThrowsArgumentNullException()
```

Use `[Theory]` when the same behavior must be verified with multiple values:

```csharp
[Theory]
[InlineData("(())", "0")]
[InlineData("()()", "0")]
[InlineData("(((", "3")]
public void SolvePartOneReturnsExpectedFinalFloor(
    string input,
    string expectedFloor)
```

A theory reduces duplication while keeping every example visible as a separate
test case.

## Puzzle algorithm tests

Puzzle tests focus on deterministic behavior:

```text
input string → answer string
```

Each completed Day must cover:

- official Part One examples;
- official Part Two examples;
- null input;
- empty input;
- whitespace-only input;
- trailing file whitespace where relevant;
- puzzle-specific edge cases;
- meaningful boundary conditions.

Puzzle tests instantiate `DayXX` directly:

```csharp
private readonly Day01 _puzzle = new();
```

There is no need to construct the complete DI container to test an isolated
algorithm.

## Input-validation policy

Every puzzle rejects:

- `null`;
- an empty string;
- whitespace-only input.

Trailing file whitespace is normalized or ignored where the puzzle format
allows it.

Tests should not invent validation rules without a real requirement.

For example, if an Advent of Code puzzle guarantees numeric input, tests should
cover missing input and relevant numeric boundaries. They should not introduce
arbitrary format rules that the puzzle does not require.

Validation exists to protect real invariants, not to maximize the number of
exception tests.

## Exception tests

Exception tests verify both the exception type and parameter name:

```csharp
var exception = Assert.Throws<ArgumentException>(
    () => _puzzle.SolvePartOne(input));

Assert.Equal("input", exception.ParamName);
```

For asynchronous methods:

```csharp
var exception = await Assert.ThrowsAsync<FileNotFoundException>(
    () => provider.GetInputAsync(
        id: puzzleId,
        inputKind: PuzzleInputKind.Demo,
        cancellationToken: CancellationToken.None));
```

Testing the parameter name helps preserve a useful public API contract.

Exception-message assertions should normally check only the meaningful part:

```csharp
Assert.Contains(
    "Puzzle input was not found",
    exception.Message);
```

Avoid asserting complete framework-generated messages because they may vary by
runtime or operating system.

## Application-service tests

`PuzzleExecutionServiceTests` verify both returned data and interactions.

Example result assertions:

```csharp
Assert.Equal(
    PuzzlePart.PartOne,
    partResult.PuzzlePart);

Assert.Equal(
    "part-one-answer",
    partResult.Answer);
```

Example behavior assertions:

```csharp
Assert.Equal(1, puzzle.PartOneCallCount);
Assert.Equal(0, puzzle.PartTwoCallCount);
Assert.Equal(1, inputProvider.CallCount);
```

This verifies that selecting Part One does not accidentally execute Part Two.

The `Both` test verifies that:

- Part One executes once;
- Part Two executes once;
- both receive the same input;
- input is loaded only once;
- results remain in the expected order.

## Hand-written fakes

Application tests use small hand-written test doubles such as:

```text
FakePuzzle
FakePuzzleInputProvider
```

These fakes record:

- call counts;
- requested puzzle ID;
- selected input kind;
- input passed to each solve method;
- configured answers.

Hand-written fakes are appropriate here because dependencies have small
interfaces and the desired behavior remains visible.

A mocking framework is not required for every interface.

## Null logger

Tests that do not inspect logging use:

```csharp
NullLogger<PuzzleExecutionService>.Instance
```

This satisfies the real constructor dependency without:

- writing files;
- configuring Serilog;
- printing output;
- mocking framework internals.

The tests verify application behavior, not whether Microsoft logging works.

## Result-model tests

Result types protect application invariants.

`PuzzlePartResultTests` and `PuzzleRunResultTests` verify cases such as:

- valid values are preserved;
- answers cannot be empty;
- duration cannot be negative;
- input kind must be supported;
- a run must contain at least one part result;
- part results cannot contain null;
- one run cannot contain duplicate parts;
- modifying the source collection does not modify the stored snapshot.

Example snapshot test:

```csharp
var sourceResults = new List<PuzzlePartResult>
{
    _partOneResult,
};

var result = new PuzzleRunResult(
    puzzleMetadata: _metadata,
    inputKind: PuzzleInputKind.Demo,
    partResults: sourceResults);

sourceResults.Add(_partTwoResult);

Assert.Single(result.PartResults);
```

This confirms that the result object owns a stable snapshot rather than a
mutable external collection.

## Infrastructure tests

File-system tests must not depend on:

- a developer's repository path;
- a personal input file;
- the current working directory;
- files left by previous test runs.

Each test instance creates a unique temporary root:

```csharp
_inputsRootPath = Path.Combine(
    Path.GetTempPath(),
    "aoc-infrastructure-tests",
    Guid.NewGuid().ToString("N"));
```

The test creates only the files it needs.

After execution, the directory is deleted:

```csharp
public void Dispose()
{
    if (Directory.Exists(_inputsRootPath))
    {
        Directory.Delete(
            _inputsRootPath,
            recursive: true);
    }
}
```

Using a GUID prevents parallel or repeated runs from sharing the same directory.

## Root-path resolver tests

`InputsRootPathResolver` is tested against a temporary hierarchy resembling
compiled CLI output:

```text
<temporary-root>/
├── Inputs/
└── src/
    └── Aoc.Cli/
        └── bin/
            └── Debug/
                └── net10.0/
```

The test starts resolution from the nested directory and expects the parent
`Inputs` directory.

A separate test verifies that a missing directory produces
`DirectoryNotFoundException`.

This protects the application from assumptions about the PowerShell working
directory.

## Dependency-injection tests

`DependencyInjectionTests` protects automatic puzzle registration.

The tests verify that:

- every public concrete `IPuzzle` type is registered;
- every puzzle is registered exactly once;
- registrations use singleton lifetime;
- puzzle identifiers are unique;
- a null service collection is rejected.

Expected types are discovered through reflection:

```csharp
typeof(Day01).Assembly
    .GetTypes()
    .Where(type =>
        type is
        {
            IsClass: true,
            IsAbstract: false,
            IsPublic: true
        }
        && typeof(IPuzzle).IsAssignableFrom(type));
```

When a new public `Day04 : IPuzzle` is added, the expected collection includes it
automatically.

## Cancellation tests

Cancellation must remain observable behavior.

Tests verify that an already-cancelled token stops execution before:

- input loading;
- Part One;
- Part Two.

The test should assert both:

```csharp
OperationCanceledException
```

and zero dependency calls.

Cancellation must not be converted into an empty or successful result.

## Deterministic tests

A reliable test produces the same result:

- on Windows;
- on Linux CI;
- in Visual Studio;
- from PowerShell;
- regardless of execution order;
- regardless of previous test runs.

Tests should avoid:

- current timestamps in expected values;
- machine-specific absolute paths;
- personal files;
- network requests;
- random values without controlled purpose;
- `Thread.Sleep`;
- shared mutable static state.

## What not to test

Do not test framework internals.

Examples:

- whether `Dictionary` stores a value;
- whether `File.ReadAllTextAsync` reads a file;
- whether Serilog can serialize JSON;
- whether xUnit executes `[Fact]`;
- whether `Stopwatch` measures time.

Test how project code uses those components and the behavior it guarantees.

## CLI verification

The interactive Spectre.Console menu is currently verified manually.

Manual verification includes:

1. application starts successfully;
2. available puzzles are listed in order;
3. Demo and Personal input can be selected;
4. Part One, Part Two, and Both execute correctly;
5. results render as a table;
6. known file errors show friendly messages;
7. Ctrl+C stops the application;
8. JSON logs are written.

The application service behind the menu is covered by automated tests.

## Running tests locally

Run the complete solution:

```powershell
dotnet test AdventOfCodeLab.slnx
```

Use the Release configuration used by CI:

```powershell
dotnet build AdventOfCodeLab.slnx `
    --configuration Release

dotnet test AdventOfCodeLab.slnx `
    --configuration Release `
    --no-build
```

Run only puzzle tests:

```powershell
dotnet test `
    .\tests\Aoc.Year2015.Tests\Aoc.Year2015.Tests.csproj
```

Run one Day:

```powershell
dotnet test `
    --filter "FullyQualifiedName~Day03Tests"
```

## Continuous integration

Every push and pull request targeting `main` runs the complete test suite.

The CI process:

```text
Restore
   ↓
Build Release
   ↓
Run tests
   ↓
Parse TRX results
   ↓
Generate CI summary
```

A PR cannot be merged until the required build-and-test check succeeds.

## Code coverage

Coverlet dependencies are available, but a published coverage report is not yet
implemented.

The planned coverage feature should:

- collect line and branch coverage;
- generate a readable report;
- upload it as a CI artifact;
- add summary metrics to GitHub Actions;
- begin as informational rather than blocking.

A high percentage is not a replacement for meaningful assertions.

## Future Markdown exporter tests

The planned exporter will require tests for:

- demo output paths;
- local output paths;
- Markdown structure;
- Part One export;
- Part Two export;
- Both export;
- repeated idempotent writes;
- preserving an existing result for the other part;
- missing directories;
- safe asynchronous file writes;
- exporter failure behavior;
- absence of input content;
- absence of duration values.

File tests should use isolated temporary directories.

## New puzzle test checklist

Every `DayXXTests` should verify:

- [ ] official Part One examples;
- [ ] official Part Two examples;
- [ ] null input;
- [ ] empty input;
- [ ] whitespace-only input;
- [ ] relevant puzzle edge cases;
- [ ] meaningful test names;
- [ ] no underscores in test names;
- [ ] XML comments;
- [ ] all tests pass locally;
- [ ] complete suite remains green.

## Common mistakes

### Testing multiple unrelated behaviors

One test should communicate one primary behavior.

### Copying personal input into tests

Use public examples and synthetic values only.

### Depending on execution duration

Assert:

```csharp
Assert.True(result.Duration >= TimeSpan.Zero);
```

Do not assert exact milliseconds.

### Sharing physical files between tests

Use a unique temporary directory per test instance.

### Testing only the final answer

Application tests should also verify dependency calls and execution order where
those behaviors matter.

### Overusing mocks

Prefer small fakes when they make behavior easier to understand.

### Ignoring failure paths

Correct behavior includes meaningful exceptions, cancellation, and no
unnecessary dependency calls.

## Related pages

- [Architecture Overview](Architecture-Overview)
- [Execution Flow](Execution-Flow)
- [Dependency Injection and Puzzle Discovery](Dependency-Injection-and-Puzzle-Discovery)
- [Input System](Input-System)
- [Structured Logging](Structured-Logging)
- [CI and Pull Request Automation](CI-and-Pull-Request-Automation)
- [Adding a New Puzzle](Adding-a-New-Puzzle)