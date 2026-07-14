# Architecture Overview

Advent of Code Lab is organized as a layered .NET application rather than a
collection of isolated puzzle scripts.

The architecture separates puzzle contracts, execution orchestration,
infrastructure, puzzle implementations, and user interaction.

## Solution structure

```mermaid
flowchart TD
    CLI["Aoc.Cli<br/>Composition root and UI"]
    APP["Aoc.Application<br/>Execution orchestration"]
    INFRA["Aoc.Infrastructure<br/>File system integrations"]
    YEAR["Aoc.Year2015<br/>Puzzle implementations"]
    ABS["Aoc.Abstractions<br/>Shared contracts and models"]

    CLI --> APP
    CLI --> INFRA
    CLI --> YEAR
    APP --> ABS
    INFRA --> ABS
    YEAR --> ABS
```

Dependencies point toward shared abstractions. Lower-level projects do not
depend on the CLI or concrete infrastructure configuration.

## Project responsibilities

| Project | Responsibility |
| --- | --- |
| `Aoc.Abstractions` | Shared contracts, puzzle identifiers, metadata, input kinds, puzzle parts, and result models |
| `Aoc.Application` | Puzzle lookup, input coordination, execution, timing, validation, and execution logging |
| `Aoc.Infrastructure` | File-system implementations such as demo and personal input loading |
| `Aoc.Year2015` | Advent of Code 2015 puzzle algorithms and automatic DI registration |
| `Aoc.Cli` | Dependency configuration, Spectre.Console interaction, error presentation, and application startup |

Each production project has a corresponding test project:

| Production project | Test project |
| --- | --- |
| `Aoc.Abstractions` | `Aoc.Abstractions.Tests` |
| `Aoc.Application` | `Aoc.Application.Tests` |
| `Aoc.Infrastructure` | `Aoc.Infrastructure.Tests` |
| `Aoc.Year2015` | `Aoc.Year2015.Tests` |

## Dependency rule

The most important architectural rule is:

> Puzzle algorithms depend only on shared puzzle abstractions.

A `DayXX` implementation must not know about:

- Spectre.Console;
- physical file paths;
- dependency-injection containers;
- Serilog configuration;
- GitHub Actions;
- Markdown result files;
- CLI error presentation.

A puzzle receives input as a string and returns an answer as a string:

```csharp
public interface IPuzzle
{
    PuzzleMetadata Metadata { get; }

    string SolvePartOne(string input);

    string SolvePartTwo(string input);
}
```

This keeps puzzle algorithms deterministic, easy to test, and reusable from
another host such as a future web application.

## Composition root

`Aoc.Cli` is the composition root.

It is responsible for creating the dependency-injection container and
connecting abstractions to concrete implementations.

Examples include:

- `IPuzzleInputProvider` → `FilePuzzleInputProvider`;
- `IPuzzleExecutionService` → `PuzzleExecutionService`;
- `ILogger<T>` → Microsoft logging with Serilog;
- all Advent of Code 2015 `IPuzzle` implementations.

The composition root knows about every application layer because it must
assemble the executable application. Other projects do not need to know how the
complete application is configured.

## Puzzle discovery

Puzzle implementations are discovered through a convention:

> Every public, non-abstract class in `Aoc.Year2015` that implements `IPuzzle`
> is registered automatically.

```csharp
services.Scan(scan => scan
    .FromAssemblyOf<Year2015AssemblyMarker>()
    .AddClasses(classes => classes.AssignableTo<IPuzzle>())
    .As<IPuzzle>()
    .WithSingletonLifetime());
```

`Year2015AssemblyMarker` identifies the assembly to scan. `IPuzzle` identifies
which classes are puzzle implementations.

As a result, adding `Day04` does not require another manual registration in the
CLI or dependency-injection extension.

## Execution boundary

The CLI does not execute puzzle algorithms directly.

It sends a request to `IPuzzleExecutionService`, which coordinates the complete
operation:

```mermaid
flowchart TD
    SELECT["User selects puzzle, input, and part"]
    SERVICE["PuzzleExecutionService validates the request"]
    INPUT["IPuzzleInputProvider loads input"]
    PUZZLE["IPuzzle solves the selected part"]
    RESULT["PuzzleRunResult is returned"]
    OUTPUT["CLI displays the result"]

    SELECT --> SERVICE
    SERVICE --> INPUT
    INPUT --> PUZZLE
    PUZZLE --> RESULT
    RESULT --> OUTPUT
```

This boundary allows the same execution service to be reused by another UI
without moving application logic into that UI.

## Input boundary

Puzzle input loading is represented by `IPuzzleInputProvider`.

The application layer requests input without knowing whether it comes from:

- a demo file;
- a personal local file;
- an embedded resource;
- a database;
- an HTTP service;
- browser-local storage.

The current implementation uses the file system, but the application contract
does not depend on that implementation.

## Logging boundary

Puzzle classes do not write logs.

`PuzzleExecutionService` records application-level execution events:

| Event ID | Event |
| ---: | --- |
| 1000 | Execution started |
| 1001 | Puzzle part completed |
| 1002 | Execution cancelled |
| 1003 | Execution failed |

The CLI configures Serilog as the concrete provider. Structured JSON files
remain an infrastructure and host concern rather than a puzzle concern.

## Result models

Execution results are represented by dedicated models instead of being printed
directly by the application service.

Important result types include:

- `PuzzlePartResult`;
- `PuzzleRunResult`;
- puzzle metadata;
- input kind;
- execution duration.

This makes results reusable by the CLI and by future output mechanisms such as
the planned Markdown result exporter.

## Architectural benefits

The current structure provides:

- isolated and testable puzzle algorithms;
- replaceable infrastructure implementations;
- a reusable application execution service;
- automatic puzzle discovery;
- centralized validation and logging;
- a thin interactive CLI;
- a clear location for future features;
- support for additional Advent of Code years.

## Related pages

- [Execution Flow](Execution-Flow)
- [Dependency Injection and Puzzle Discovery](Dependency-Injection-and-Puzzle-Discovery)
- [Input System](Input-System)
- [Structured Logging](Structured-Logging)
- [Testing Strategy](Testing-Strategy)
- [Adding a New Puzzle](Adding-a-New-Puzzle)