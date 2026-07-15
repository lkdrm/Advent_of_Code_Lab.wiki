# Adding a New Puzzle

This guide describes the complete process for adding another Advent of Code day to Advent of Code Lab.

A puzzle day is considered complete only when its implementation, tests, demo input, documentation, CLI integration, and CI verification are all ready.

## Completion definition

Every new puzzle day must include:

- a `DayXX` class implementing `IPuzzle`;
- correct puzzle metadata;
- Part One and Part Two;
- puzzle-appropriate input validation;
- XML documentation comments;
- a safe demo input;
- unit tests for both parts;
- null, empty, and whitespace input tests;
- automatic dependency-injection discovery;
- a detailed guide under `docs/{year}`;
- an updated puzzle table and progress status in `README.md`;
- successful execution through the CLI;
- a green GitHub Actions run.

## Example file set

For Advent of Code 2015 Day 04, the expected files are:

```text
src/Aoc.Year2015/Puzzles/Day04.cs
tests/Aoc.Year2015.Tests/Day04Tests.cs
src/Aoc.Abstractions/Inputs/demo/2015/day04.txt
docs/2015/day04-the-ideal-stocking-stuffer.md
```

The following existing files also require review or updates:

```text
src/Aoc.Abstractions/Aoc.Abstractions.csproj
README.md
```

No manual Day registration should be added to `Program.cs` or `DependencyInjection.cs`.

## 1. Read and model the puzzle

Before writing code, identify:

- the exact input format;
- the required output for Part One;
- the additional rule introduced by Part Two;
- whether both parts can share parsing or helper logic;
- useful data structures;
- meaningful edge cases;
- expected time and space complexity.

Separate the Advent of Code story from the actual computational problem.

Write down a small worked example before implementing the full algorithm.

## 2. Create a dedicated branch

Start from the latest `main`:

```powershell
git switch main
git pull --ff-only
git switch -c feature/day04
```

Keep the branch focused on one puzzle day and its required integration changes.

See [[Development Workflow]] for the complete branching and pull-request process.

## 3. Create the Day class

Add the implementation under the year project:

```text
src/Aoc.Year2015/Puzzles/Day04.cs
```

Use a two-digit day number in class and filename names:

```text
Day01
Day02
Day03
Day04
```

Basic template:

```csharp
using Aoc.Abstractions.Puzzles;

namespace Aoc.Year2015.Puzzles;

/// <summary>
/// Solves Advent of Code 2015, Day 04:
/// The Ideal Stocking Stuffer.
/// </summary>
/// <remarks>
/// The puzzle searches for the lowest positive integer that produces
/// an MD5 hash with the required hexadecimal prefix.
/// </remarks>
public sealed class Day04 : IPuzzle
{
    /// <inheritdoc />
    public PuzzleMetadata Metadata { get; } = new(
        id: new(2015, 4),
        title: "The Ideal Stocking Stuffer",
        description: "Searches for an integer that produces an MD5 hash with a required prefix.");

    /// <summary>
    /// Solves Part One of the puzzle.
    /// </summary>
    /// <param name="input">The secret key used to generate candidate hashes.</param>
    /// <returns>The Part One answer.</returns>
    public string SolvePartOne(string input)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(input);

        // Implement Part One.
        throw new NotImplementedException();
    }

    /// <summary>
    /// Solves Part Two of the puzzle.
    /// </summary>
    /// <param name="input">The secret key used to generate candidate hashes.</param>
    /// <returns>The Part Two answer.</returns>
    public string SolvePartTwo(string input)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(input);

        // Implement Part Two.
        throw new NotImplementedException();
    }
}
```

Replace the generic method descriptions and return descriptions with puzzle-specific explanations before the pull request is complete.

## 4. Define correct metadata

Every puzzle exposes `PuzzleMetadata`:

```csharp
public PuzzleMetadata Metadata { get; } = new(
    id: new(2015, 4),
    title: "The Ideal Stocking Stuffer",
    description: "Searches for an integer that produces an MD5 hash with a required prefix.");
```

Metadata must contain:

- the correct event year;
- the correct day number;
- the official puzzle title;
- a concise description of the computational task.

The combination of year and day forms the unique `PuzzleId`.

Duplicate identifiers are rejected during application startup.

## 5. Choose an input-validation policy

All current puzzle methods reject null, empty, and whitespace-only input:

```csharp
ArgumentException.ThrowIfNullOrWhiteSpace(input);
```

This produces:

| Input | Exception |
| --- | --- |
| `null` | `ArgumentNullException` |
| `""` | `ArgumentException` |
| whitespace only | `ArgumentException` |

Add additional validation only when it represents a real puzzle-domain invariant.

Do not reject valid puzzle input merely because a demo example does not contain a particular value.

Do not silently invent replacement values for invalid input.

## 6. Implement shared logic once

When Part One and Part Two differ only by a parameter, extract a private helper instead of copying the complete algorithm.

Example shape:

```csharp
public string SolvePartOne(string input)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(input);
    return FindAnswer(input.Trim(), requiredPrefixLength: 5).ToString();
}

public string SolvePartTwo(string input)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(input);
    return FindAnswer(input.Trim(), requiredPrefixLength: 6).ToString();
}

private static int FindAnswer(string secretKey, int requiredPrefixLength)
{
    // Shared search algorithm.
}
```

The helper should describe the shared domain operation rather than Part One or Part Two specifically.

## 7. Keep the puzzle class stateless

Puzzle implementations are registered as singletons.

Therefore, a Day class should not keep mutable execution state in instance fields.

Prefer:

- local variables;
- immutable metadata;
- pure private helpers;
- immutable value types where useful.

Avoid:

- storing the current answer in a field;
- caching input in mutable instance state without a deliberate thread-safety design;
- depending on previous executions;
- writing directly to the console;
- opening input files;
- configuring logging.

The same puzzle instance must behave correctly across repeated executions.

## 8. Return answers as strings

`IPuzzle` uses a common string result contract:

```csharp
string SolvePartOne(string input);
string SolvePartTwo(string input);
```

Convert the final domain result at the boundary:

```csharp
return answer.ToString();
```

This keeps the execution pipeline independent from whether a puzzle naturally produces an integer, a large number, text, or another printable result.

## 9. Add the demo input

Create:

```text
src/Aoc.Abstractions/Inputs/demo/2015/day04.txt
```

The filename must use a two-digit day number.

The demo input must be safe to publish. Do not copy personal Advent of Code input into this file.

Use an official example value or another small representative input that can be documented and tested.

## 10. Configure demo-input copying

The current project explicitly copies each demo input into the runtime output directory.

Add the new file to `src/Aoc.Abstractions/Aoc.Abstractions.csproj`:

```xml
<None Update="Inputs\demo\2015\day04.txt">
  <CopyToOutputDirectory>Always</CopyToOutputDirectory>
</None>
```

After building, verify that the file exists under:

```text
<Aoc.Cli output>/Inputs/demo/2015/day04.txt
```

If the project later adopts a wildcard copy rule, this manual project-file step can be removed from the per-Day workflow.

See [[Input System]] for runtime path resolution.

## 11. Create the test class

Add:

```text
tests/Aoc.Year2015.Tests/Day04Tests.cs
```

Basic structure:

```csharp
using Aoc.Year2015.Puzzles;

namespace Aoc.Year2015.Tests;

/// <summary>
/// Contains automated checks for Advent of Code 2015, Day 04.
/// </summary>
public sealed class Day04Tests
{
    private readonly Day04 _puzzle = new();

    /// <summary>
    /// Verifies the official Part One examples.
    /// </summary>
    /// <param name="input">The secret key.</param>
    /// <param name="expectedAnswer">The expected lowest integer.</param>
    [Theory]
    [InlineData("example", "expected")]
    public void SolvePartOneWhenSecretKeyIsProvidedReturnsLowestMatchingNumber(
        string input,
        string expectedAnswer)
    {
        // Act.
        var result = _puzzle.SolvePartOne(input);

        // Assert.
        Assert.Equal(expectedAnswer, result);
    }
}
```

Replace placeholder inputs and answers with verified examples.

## 12. Test both puzzle parts

At minimum, add coverage for:

- Part One examples;
- Part Two examples when official practical examples exist;
- shared helper behavior through the public methods;
- meaningful boundary cases;
- null input;
- empty input;
- whitespace-only input.

Part Two examples for computationally expensive puzzles must remain suitable for a fast unit-test suite. Do not add a test that makes every CI run unnecessarily slow without first considering a smaller verified case or a separately testable helper.

## 13. Test invalid input consistently

Null test:

```csharp
[Fact]
public void SolvePartOneWhenInputIsNullThrowsArgumentNullException()
{
    // Act.
    var exception = Assert.Throws<ArgumentNullException>(
        () => _puzzle.SolvePartOne(null!));

    // Assert.
    Assert.Equal("input", exception.ParamName);
}
```

Empty and whitespace test:

```csharp
[Theory]
[InlineData("")]
[InlineData(" ")]
[InlineData("\r\n")]
public void SolvePartOneWhenInputIsEmptyOrWhitespaceThrowsArgumentException(
    string input)
{
    // Act.
    var exception = Assert.Throws<ArgumentException>(
        () => _puzzle.SolvePartOne(input));

    // Assert.
    Assert.Equal("input", exception.ParamName);
}
```

Add the corresponding checks for Part Two.

Always invoke the Day class under test. A copied test that accidentally constructs another Day class can remain green while failing to verify the intended implementation.

## 14. Follow the test-naming convention

Test names contain no underscores.

Use the pattern:

```text
MethodWhenConditionReturnsOrThrowsExpectedResult
```

Examples:

```text
SolvePartOneWhenSecretKeyIsProvidedReturnsLowestMatchingNumber
SolvePartTwoWhenInputIsNullThrowsArgumentNullException
SolvePartTwoWhenInputIsWhitespaceThrowsArgumentException
```

The name should explain the scenario and expected behavior without opening the test body.

## 15. Verify automatic puzzle discovery

Do not add this:

```csharp
services.AddSingleton<IPuzzle, Day04>();
```

The year assembly is scanned automatically:

```csharp
services.Scan(scan => scan
    .FromAssemblyOf<Year2015AssemblyMarker>()
    .AddClasses(classes => classes.AssignableTo<IPuzzle>())
    .As<IPuzzle>()
    .WithSingletonLifetime());
```

A public, concrete `Day04` class implementing `IPuzzle` is discovered automatically.

The existing dependency-injection tests verify that:

- every public puzzle implementation is registered exactly once;
- all puzzles use singleton lifetime;
- all registered puzzle identifiers are unique.

Run those tests after adding the class.

See [[Dependency Injection and Puzzle Discovery]] for the registration design.

## 16. Create the puzzle guide

Add:

```text
docs/2015/day04-the-ideal-stocking-stuffer.md
```

The guide should explain:

- the puzzle goal in original words;
- Part One;
- Part Two;
- input format;
- algorithm design;
- data structures and APIs;
- shared helper logic;
- a step-by-step example;
- complexity;
- performance considerations;
- common mistakes;
- unit-test strategy;
- CLI and DI integration;
- key C# learning points.

Do not reproduce the complete copyrighted Advent of Code problem statement.

Link to the official puzzle page instead.

## 17. Update the README

Add the puzzle to the `Available puzzles` table:

```markdown
| 04 | [The Ideal Stocking Stuffer](https://adventofcode.com/2015/day/4) | MD5 hashing, brute-force search, byte inspection | [Read guide](docs/2015/day04-the-ideal-stocking-stuffer.md) |
```

Update progress indicators from `3 / 25` to `4 / 25` only after the complete Day is ready.

Keep roadmap text and completed-puzzle lists consistent.

## 18. Run focused tests

```powershell
dotnet test tests/Aoc.Year2015.Tests/Aoc.Year2015.Tests.csproj `
    --filter "FullyQualifiedName~Day04Tests"
```

Then run the complete puzzle test project:

```powershell
dotnet test tests/Aoc.Year2015.Tests/Aoc.Year2015.Tests.csproj
```

Focused tests provide fast feedback, but they do not replace full-solution verification.

## 19. Run complete verification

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

All projects and tests must remain green.

## 20. Verify through the CLI

Run:

```powershell
dotnet run --project src/Aoc.Cli/Aoc.Cli.csproj
```

Verify that:

1. Day 04 appears automatically in the puzzle menu;
2. its title and identifier are correct;
3. demo input loads successfully;
4. Part One runs;
5. Part Two runs;
6. Both runs both parts;
7. answers and durations appear in the results table;
8. execution events appear in structured logs;
9. the application can run another puzzle afterward.

## 21. Review the final file set

Run:

```powershell
git status --short
git diff
git diff --check
```

Expected logical changes for Day 04 include:

```text
Day04.cs
Day04Tests.cs
day04.txt demo input
Aoc.Abstractions.csproj demo-copy entry
Day 04 guide
README progress and puzzle table
```

Personal input, logs, build outputs, and local results must not appear.

## 22. Open the pull request

Complete the puzzle fields:

| Field | Example |
| --- | --- |
| Year | `2015` |
| Day | `04` |
| Title | `The Ideal Stocking Stuffer` |

Complete the Day class, unit-test, and global checklists.

Leave the automated change-summary and CI-result sections under GitHub Actions control.

Do not merge until the required build-and-test check is green.

## New puzzle checklist

- [ ] A focused feature branch was created from the latest `main`.
- [ ] The puzzle was analyzed before implementation.
- [ ] `DayXX.cs` implements `IPuzzle`.
- [ ] Metadata contains the correct year, day, title, and description.
- [ ] Part One is implemented.
- [ ] Part Two is implemented.
- [ ] Shared logic is extracted where appropriate.
- [ ] The class is stateless and safe for singleton registration.
- [ ] Input validation follows the project policy.
- [ ] XML documentation comments are complete.
- [ ] A safe demo input was added.
- [ ] The demo file is copied to runtime output.
- [ ] `DayXXTests.cs` covers both parts.
- [ ] Null, empty, and whitespace inputs are tested.
- [ ] Test names contain no underscores.
- [ ] Tests invoke the correct Day class.
- [ ] Automatic DI discovery is verified.
- [ ] A detailed guide was added under `docs/{year}`.
- [ ] `README.md` was updated.
- [ ] Focused tests pass.
- [ ] The complete solution builds.
- [ ] All tests pass.
- [ ] `git diff --check` reports no problems.
- [ ] The puzzle works through the CLI.
- [ ] Structured logs contain the expected execution events.
- [ ] No personal input or generated local files are staged.
- [ ] The pull-request checklist is complete.
- [ ] Required CI checks are green before merge.

## Related pages

- [[Development Workflow]] — branch, commit, pull-request, and merge process.
- [[Dependency Injection and Puzzle Discovery]] — automatic puzzle registration.
- [[Input System]] — demo and personal input behavior.
- [[Testing Strategy]] — test organization and naming conventions.
- [[Structured Logging]] — execution lifecycle events.
- [[CI and Pull Request Automation]] — automated validation and reporting.
- [[Troubleshooting]] — common integration failures.
