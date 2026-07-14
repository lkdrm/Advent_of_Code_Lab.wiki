# Execution Flow

This page explains what happens between selecting a puzzle in the interactive
menu and seeing its answer.

The execution flow is split between the CLI, application service, input
provider, puzzle implementation, result models, and logging pipeline.

## High-level sequence

```mermaid
sequenceDiagram
    actor User
    participant CLI as MainConsoleMenu
    participant Service as PuzzleExecutionService
    participant Input as IPuzzleInputProvider
    participant Puzzle as IPuzzle

    User->>CLI: Select puzzle, input kind, and part
    CLI->>Service: ExecuteAsync(...)
    Service->>Input: GetInputAsync(...)
    Input-->>Service: Input string
    Service->>Puzzle: SolvePartOne or SolvePartTwo
    Puzzle-->>Service: Answer string
    Service-->>CLI: PuzzleRunResult
    CLI-->>User: Formatted result table
```

The CLI coordinates user interaction, while `PuzzleExecutionService` owns the
application execution workflow.

## 1. Interactive selection

`MainConsoleMenu` starts an interactive loop and displays the application title.

The user selects:

1. a registered puzzle;
2. `Demo` or `Personal` input;
3. `Part One`, `Part Two`, or `Both`.

The CLI receives available puzzles through dependency injection:

```csharp
IPuzzle[] availablePuzzles
```

It does not construct `DayXX` objects or search assemblies itself.

## 2. Execution request

After the selections are complete, the CLI calls:

```csharp
var results = await executionService.ExecuteAsync(
    id: selectedPuzzle.Metadata.Id,
    puzzlePart: selectedPuzzlePart,
    inputKind: selectedInputKind,
    cancellationToken: cancellationTokenSource.Token);
```

The request contains only application-level values:

- `PuzzleId`;
- `PuzzlePart`;
- `PuzzleInputKind`;
- `CancellationToken`.

The application service does not receive Spectre.Console controls or physical
file paths.

## 3. Request validation

`PuzzleExecutionService` validates the request before loading input or executing
a puzzle.

Validation occurs in this order:

1. throw if cancellation was already requested;
2. validate the requested `PuzzlePart`;
3. validate the requested `PuzzleInputKind`;
4. find the registered puzzle by `PuzzleId`.

Invalid enum values produce `ArgumentOutOfRangeException`.

An unknown puzzle identifier produces `KeyNotFoundException`.

Validation happens before `ExecutionStarted` is logged because an invalid
request is not considered a started puzzle execution.

## 4. Execution-started event

After validation and puzzle lookup succeed, the service records:

```text
Event ID: 1000
Event name: ExecutionStarted
Level: Information
```

The structured event contains:

- puzzle identifier;
- requested puzzle part;
- input kind.

Input content is never included.

## 5. Input loading

The service asks `IPuzzleInputProvider` to load the selected input:

```csharp
var input = await _inputProvider.GetInputAsync(
    id,
    inputKind,
    cancellationToken);
```

The application service knows that it needs puzzle input, but it does not know
how that input is stored.

The current infrastructure implementation resolves either:

```text
Inputs/demo/{year}/dayXX.txt
```

or:

```text
Inputs/local/{year}/dayXX.txt
```

Input loading is asynchronous because it performs file-system I/O.

## 6. Part selection

The service selects the requested solve method:

| Requested value | Executed methods |
| --- | --- |
| `PartOne` | `SolvePartOne` |
| `PartTwo` | `SolvePartTwo` |
| `Both` | `SolvePartOne`, then `SolvePartTwo` |

When `Both` is selected, the input is loaded only once and passed to both solve
methods.

Each part produces its own `PuzzlePartResult`.

## 7. Puzzle execution and timing

Puzzle algorithms are synchronous:

```csharp
string SolvePartOne(string input);
string SolvePartTwo(string input);
```

`ExecutePart` receives the selected method as a delegate:

```csharp
Func<string, string> solve
```

The method is measured with `Stopwatch`:

```csharp
var stopWatch = Stopwatch.StartNew();
var answer = solve(input);
stopWatch.Stop();
```

The measured duration includes only the puzzle algorithm.

It does not include:

- menu interaction;
- file loading;
- result rendering;
- JSON log serialization;
- a future Markdown export.

This keeps timing focused on algorithm execution.

## 8. Part-completed event

After a puzzle part finishes successfully, the application records:

```text
Event ID: 1001
Event name: PuzzlePartCompleted
Level: Information
```

The event contains:

- puzzle identifier;
- completed puzzle part;
- execution duration in milliseconds.

For `Both`, two completion events are produced:

```text
ExecutionStarted
PuzzlePartCompleted: PartOne
PuzzlePartCompleted: PartTwo
```

## 9. Structured result creation

Each completed part becomes:

```csharp
new PuzzlePartResult(
    puzzlePart,
    answer,
    stopWatch.Elapsed);
```

The complete request becomes:

```csharp
new PuzzleRunResult(
    puzzle.Metadata,
    inputKind,
    partResults);
```

`PuzzleRunResult` contains all data required by a presentation or export layer:

- puzzle metadata;
- input kind;
- one or more part results;
- answers;
- execution durations.

The application service returns data instead of printing it directly.

## 10. Result presentation

The CLI receives `PuzzleRunResult` and displays a Spectre.Console table:

| Part | Answer | Duration |
| --- | --- | --- |
| Part One | Puzzle answer | Execution time |
| Part Two | Puzzle answer | Execution time |

Markup-sensitive values are escaped before rendering.

The presentation logic remains in `Aoc.Cli`; the application service does not
depend on Spectre.Console.

## Cancellation flow

The application uses a shared `CancellationTokenSource`.

When Ctrl+C requests cancellation:

1. the cancellation token is signalled;
2. asynchronous input loading can stop;
3. `OperationCanceledException` travels through the application service;
4. the service logs `ExecutionCancelled`;
5. the CLI exits its menu loop.

The cancellation event is:

```text
Event ID: 1002
Event name: ExecutionCancelled
Level: Information
```

Cancellation is rethrown instead of being converted into a successful result.

## Failure flow

Exceptions produced during input loading or puzzle execution are logged by
`PuzzleExecutionService` and then rethrown.

```text
Event ID: 1003
Event name: ExecutionFailed
Level: Error
```

The structured log contains diagnostic exception details.

The CLI converts known infrastructure exceptions into user-friendly messages:

| Exception | CLI behavior |
| --- | --- |
| `FileNotFoundException` | Explains that the input file was not found |
| `UnauthorizedAccessException` | Explains that the file cannot be accessed |
| `IOException` | Explains that the file could not be read |
| Unexpected exception | Refers the user to the `Logs` directory |
| Requested cancellation | Exits the menu |

Unexpected exception details are not printed into the interactive UI. They
remain available in structured JSON logs.

## Run-again loop

After a successful execution or recoverable error, the CLI asks:

```text
Run another puzzle?
```

If the user confirms, the menu starts again.

If the user declines or cancellation was requested, the loop ends.

## Responsibility summary

| Component | Owns |
| --- | --- |
| `MainConsoleMenu` | User selections, result display, friendly errors, run-again loop |
| `PuzzleExecutionService` | Validation, puzzle lookup, orchestration, timing, application logging |
| `IPuzzleInputProvider` | Input retrieval |
| `IPuzzle` | Puzzle algorithm |
| `PuzzlePartResult` | One answer and its duration |
| `PuzzleRunResult` | Complete structured execution result |
| Serilog | Persistent structured JSON output |

## Planned extension

The Markdown result exporter will consume structured execution results rather
than call puzzle implementations directly.

It must not change:

- puzzle algorithms;
- input loading;
- execution timing;
- CLI selection;
- existing result models without a justified requirement.

Exporter failures will be handled separately so a successfully calculated
answer is not hidden by an output-file problem.

## Related pages

- [Architecture Overview](Architecture-Overview)
- [Input System](Input-System)
- [Structured Logging](Structured-Logging)
- [Testing Strategy](Testing-Strategy)
- [Adding a New Puzzle](Adding-a-New-Puzzle)