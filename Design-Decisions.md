# Design Decisions

This page records important architectural and development decisions made in
Advent of Code Lab.

The purpose is to preserve not only what the project does, but why a particular
approach was selected.

## Decision statuses

| Status | Meaning |
| --- | --- |
| Proposed | The idea is being considered but is not implemented |
| Accepted | The decision is implemented and currently active |
| Superseded | A newer decision replaced the original approach |
| Rejected | The option was evaluated but intentionally not selected |

## Decision index

| ID | Decision | Status |
| --- | --- | :---: |
| DD-001 | Use a layered multi-project solution | Accepted |
| DD-002 | Keep `IPuzzle` as a minimal execution contract | Accepted |
| DD-003 | Return puzzle answers as strings | Accepted |
| DD-004 | Keep puzzle algorithms synchronous | Accepted |
| DD-005 | Use asynchronous APIs for I/O | Accepted |
| DD-006 | Use validated structured result models | Accepted |
| DD-007 | Keep the CLI as the composition root | Accepted |
| DD-008 | Hide file access behind `IPuzzleInputProvider` | Accepted |
| DD-009 | Resolve runtime paths from `AppContext.BaseDirectory` | Accepted |
| DD-010 | Discover puzzles through assembly scanning | Accepted |
| DD-011 | Register puzzle implementations as singletons | Accepted |
| DD-012 | Log execution at the application boundary | Accepted |
| DD-013 | Separate user-facing errors from diagnostic logs | Accepted |
| DD-014 | Keep personal puzzle input outside Git | Accepted |
| DD-015 | Test each architectural layer independently | Accepted |
| DD-016 | Require PR and green CI before merge | Accepted |
| DD-017 | Keep code-related guides in the repository | Accepted |
| DD-018 | Use Wiki for architectural and educational documentation | Accepted |
| DD-019 | Export puzzle results to Markdown | Proposed |
| DD-020 | Publish code coverage as informational CI data | Proposed |
| DD-021 | Consider a browser-based GitHub Pages runner | Proposed |

---

# Accepted decisions

## DD-001: Use a layered multi-project solution

### Context

A simple Advent of Code repository could contain one console project with one
file per day.

That approach is sufficient for storing puzzle answers, but it provides limited
practice with application architecture, dependency inversion, infrastructure
boundaries, and testing.

### Decision

Split the solution into focused projects:

```text
Aoc.Abstractions
Aoc.Application
Aoc.Infrastructure
Aoc.Year2015
Aoc.Cli
```

Create corresponding test projects.

### Consequences

Benefits:

- responsibilities have clear owners;
- puzzle algorithms remain isolated;
- infrastructure can be replaced;
- application behavior can be tested without the CLI;
- additional years can be added cleanly;
- the repository demonstrates production-style .NET structure.

Costs:

- more projects and files;
- more dependency configuration;
- architecture may look larger than the puzzle domain requires.

The additional structure is intentional because AoC Lab is a learning platform,
not only an answer archive.

---

## DD-002: Keep `IPuzzle` as a minimal execution contract

### Context

Every puzzle has metadata and two executable parts.

The application needs one common representation for all puzzle days and years.

### Decision

Use a small interface:

```csharp
public interface IPuzzle
{
    PuzzleMetadata Metadata { get; }

    string SolvePartOne(string input);

    string SolvePartTwo(string input);
}
```

### Consequences

Benefits:

- every puzzle has the same execution shape;
- CLI and application services do not depend on concrete Day classes;
- puzzles can be discovered automatically;
- algorithms are easy to test;
- another host can reuse the same implementations.

Costs:

- puzzle-specific input types remain private implementation details;
- all answers cross the application boundary as strings.

The interface should remain small. Infrastructure behavior does not belong in
`IPuzzle`.

---

## DD-003: Return puzzle answers as strings

### Context

Advent of Code answers may be:

- integers;
- very large numbers;
- text;
- encoded sequences;
- coordinates;
- calculated identifiers.

A common answer type is required.

### Decision

Both puzzle parts return:

```csharp
string
```

### Consequences

Benefits:

- every answer has one presentation type;
- no generic puzzle interface is required;
- result tables and Markdown export remain simple;
- numeric and textual answers are handled uniformly.

Costs:

- numeric type information is lost at the execution boundary;
- puzzle implementations must convert final values to strings.

Calculations should still use appropriate internal types. Only the final answer
is converted.

---

## DD-004: Keep puzzle algorithms synchronous

### Context

Puzzle algorithms are CPU-bound operations over an input string.

Using `async` without asynchronous work would add state machines without
providing useful concurrency.

### Decision

Keep:

```csharp
string SolvePartOne(string input);
string SolvePartTwo(string input);
```

synchronous.

### Consequences

Benefits:

- puzzle methods remain simple;
- algorithms are easy to reason about;
- no fake `Task.FromResult` is required;
- timing measures the actual calculation.

Costs:

- an extremely long-running solver cannot asynchronously yield;
- cancellation cannot interrupt a purely synchronous algorithm unless explicitly
  designed into it.

This decision can be revisited if a future puzzle performs genuine asynchronous
work.

---

## DD-005: Use asynchronous APIs for I/O

### Context

Reading files is an I/O operation and can wait on the operating system.

Blocking the calling thread is unnecessary.

### Decision

Use:

```csharp
Task<string> GetInputAsync(...)
```

and:

```csharp
File.ReadAllTextAsync(...)
```

with a `CancellationToken`.

### Consequences

Benefits:

- input loading does not block unnecessarily;
- cancellation can stop file reading;
- the contract supports future remote input sources;
- application orchestration practices async correctly.

Cost:

- async must be propagated through the application service and CLI.

The rule is:

> Async for genuine I/O, synchronous execution for current CPU-bound puzzles.

---

## DD-006: Use validated structured result models

### Context

Printing answers directly inside `PuzzleExecutionService` would couple
application behavior to one UI.

The application also needs to preserve metadata, selected input kind, puzzle
parts, answers, and durations.

### Decision

Return:

```text
PuzzlePartResult
PuzzleRunResult
```

instead of printing values.

Constructors validate their invariants and store stable snapshots.

### Consequences

Benefits:

- CLI receives reusable structured data;
- a future exporter can consume the same result;
- result invariants are centralized;
- tests can verify application output independently from rendering;
- source collection changes do not mutate an existing run result.

Costs:

- additional model types and constructor validation;
- some data is copied to preserve snapshots.

---

## DD-007: Keep the CLI as the composition root

### Context

One location must know how abstractions map to concrete implementations.

Allowing every project to construct its dependencies would spread
configuration across the solution.

### Decision

Use:

```text
Aoc.Cli/Program.cs
```

as the composition root.

It configures:

- input root path;
- log directory;
- Serilog;
- dependency injection;
- application services;
- puzzle discovery;
- the interactive menu.

### Consequences

Benefits:

- object creation is centralized;
- application and puzzle layers remain host-independent;
- another executable can define a different composition root.

Cost:

- `Program.cs` references all production projects because it assembles them.

That dependency is intentional at the executable boundary.

---

## DD-008: Hide file access behind `IPuzzleInputProvider`

### Context

Application orchestration needs input but should not know whether it comes from
a file, database, HTTP service, or browser.

### Decision

Depend on:

```csharp
IPuzzleInputProvider
```

and implement physical file access in:

```csharp
FilePuzzleInputProvider
```

### Consequences

Benefits:

- application tests use a fake provider;
- file-system tests remain in Infrastructure;
- input storage can change without modifying puzzle algorithms;
- paths do not leak into the application contract.

Cost:

- an interface and infrastructure implementation are required for a small file
  operation.

---

## DD-009: Resolve runtime paths from `AppContext.BaseDirectory`

### Context

The current working directory depends on how the application is started.

Visual Studio, PowerShell, CI, and the compiled executable may all use different
working directories.

### Decision

Start runtime path resolution from:

```csharp
AppContext.BaseDirectory
```

and search the directory hierarchy for `Inputs`.

### Consequences

Benefits:

- CLI works when launched from different directories;
- runtime behavior does not depend on PowerShell location;
- compiled output remains self-contained.

Cost:

- required runtime directories must be copied or created correctly.

---

## DD-010: Discover puzzles through assembly scanning

### Context

Manual registration required one new line for every Day:

```csharp
services.AddSingleton<IPuzzle, Day01>();
services.AddSingleton<IPuzzle, Day02>();
services.AddSingleton<IPuzzle, Day03>();
```

Forgetting the registration caused a puzzle to compile successfully but remain
invisible to the CLI.

### Decision

Use Scrutor to scan the targeted year assembly:

```csharp
services.Scan(scan => scan
    .FromAssemblyOf<Year2015AssemblyMarker>()
    .AddClasses(classes => classes.AssignableTo<IPuzzle>())
    .As<IPuzzle>()
    .WithSingletonLifetime());
```

### Consequences

Benefits:

- new Days are discovered automatically;
- registration does not grow with every puzzle;
- the convention is verified by tests;
- only one known assembly is scanned.

Costs:

- registration becomes convention-based rather than explicitly listed;
- puzzle classes must be public and implement `IPuzzle`;
- reflection and Scrutor become part of startup.

A separate `[Puzzle]` attribute was rejected because `IPuzzle` already identifies
the intended implementations.

---

## DD-011: Register puzzle implementations as singletons

### Context

Current puzzle implementations contain no mutable execution state.

All request-specific values are local variables or method parameters.

### Decision

Register each `IPuzzle` with singleton lifetime.

### Consequences

Benefits:

- only one instance of every Day is created;
- object creation is minimal;
- the lifetime matches stateless algorithm services.

Risk:

- mutable state added later would be shared across executions.

Therefore, Day classes must remain stateless.

---

## DD-012: Log execution at the application boundary

### Context

Puzzle algorithms should not depend on logging infrastructure.

The application still needs diagnostic information for started, completed,
cancelled, and failed executions.

### Decision

Inject:

```csharp
ILogger<PuzzleExecutionService>
```

into the execution service and use source-generated logging events.

Do not inject loggers into `DayXX`.

### Consequences

Benefits:

- lifecycle events are recorded in one location;
- algorithms remain deterministic;
- structured properties stay consistent;
- logging provider remains replaceable;
- tests can use `NullLogger<T>`.

Cost:

- internal algorithm steps are not logged automatically.

That is acceptable because normal puzzle calculations do not require
application-level logging.

---

## DD-013: Separate user-facing errors from diagnostic logs

### Context

Stack traces are useful for developers but harmful to an interactive user
experience.

A short CLI error does not contain enough information for diagnosis.

### Decision

`PuzzleExecutionService` logs exceptions and rethrows them.

`MainConsoleMenu`:

- presents friendly messages for known file errors;
- exits cleanly on cancellation;
- refers unexpected failures to the `Logs` directory.

### Consequences

Benefits:

- CLI remains readable;
- logs preserve full diagnostic data;
- the same exception is not printed as a stack trace to the user;
- failures are not swallowed.

Cost:

- developers must inspect logs for unexpected failures.

---

## DD-014: Keep personal puzzle input outside Git

### Context

Advent of Code personal input belongs to the individual account that downloaded
it.

It should not become public repository data.

### Decision

Separate inputs into:

```text
Inputs/demo/
Inputs/local/
```

Commit demo examples and ignore local personal data.

Never write input content to logs or result Markdown.

### Consequences

Benefits:

- personal data remains private;
- public examples keep the repository runnable;
- tests use safe synthetic input.

Cost:

- every developer must create their own local personal files.

---

## DD-015: Test each architectural layer independently

### Context

One end-to-end test suite would make failures harder to locate and could depend
on real file paths or UI behavior.

### Decision

Use separate xUnit projects for:

- abstractions;
- application behavior;
- infrastructure;
- puzzle algorithms and registration.

Use hand-written fakes and temporary directories where appropriate.

### Consequences

Benefits:

- tests remain focused;
- failures identify the responsible layer;
- personal files are not required;
- application orchestration is tested without Spectre.Console;
- infrastructure behavior is tested without repository paths.

Cost:

- some test-support types are required.

---

## DD-016: Require PR and green CI before merge

### Context

Local results can differ from a clean Linux environment.

Direct pushes to `main` provide less review and less evidence.

### Decision

Protect `main` and require:

- a pull request;
- Release build;
- complete automated test suite;
- successful required CI check.

### Consequences

Benefits:

- every merged change has validation history;
- Linux catches path and casing issues;
- broken builds are blocked;
- automated PR summaries record evidence.

Cost:

- even small changes require a PR and workflow run.

That cost is accepted because the repository is also a CI/CD learning project.

---

## DD-017: Keep code-related guides in the repository

### Context

Puzzle guides describe code that changes through pull requests.

Storing them only in Wiki would separate documentation updates from the code
review that requires them.

### Decision

Keep Day guides in:

```text
docs/{year}/
```

and update them through normal PRs.

### Consequences

Benefits:

- code and guide change together;
- CI and review see documentation changes;
- repository history preserves the exact version.

Cost:

- detailed guides add files to the main repository.

---

## DD-018: Use Wiki for architectural and educational documentation

### Context

README should remain an approachable project entry point.

Large architecture deep dives would make it difficult to scan.

### Decision

Use Wiki for:

- architecture explanations;
- reusable C# concepts;
- execution flows;
- development decisions;
- troubleshooting;
- learning notes.

### Consequences

Benefits:

- README remains focused;
- long-form knowledge has clear navigation;
- learning material can grow independently.

Costs:

- Wiki has separate Git history;
- Wiki changes do not pass through the main CI workflow;
- information must not be duplicated inconsistently.

---

# Proposed decisions

## DD-019: Export puzzle results to Markdown

### Context

The CLI currently displays results, but completed answers are not stored in a
structured historical document.

### Proposed direction

Write results under:

```text
Results/demo/{year}/dayXX.md
Results/local/{year}/dayXX.md
```

Rules:

- demo results may be committed;
- local results remain ignored;
- input content is never written;
- duration remains in logs, not result Markdown;
- repeated export updates rather than duplicates;
- running one part preserves the other part;
- exporter failure must not hide a calculated answer;
- file behavior must be tested in temporary directories.

The exact abstraction and integration boundary will be decided during
implementation.

---

## DD-020: Publish code coverage as informational CI data

### Context

All tests can pass while some production branches remain unexecuted.

### Proposed direction

Collect line and branch coverage, generate a readable report, upload it as a CI
artifact, and display summary metrics.

Coverage should initially be informational rather than block PRs.

A useful test suite is more important than maximizing a percentage.

---

## DD-021: Consider a browser-based GitHub Pages runner

### Context

A future user could select or upload a local input file and run a puzzle without
installing the .NET CLI.

### Proposed direction

Evaluate a Blazor WebAssembly host that:

- reuses puzzle abstractions where possible;
- processes input only in the browser;
- does not upload personal input to a server;
- can be deployed through GitHub Pages.

This remains an idea and is not part of the current implementation roadmap.

---

# Updating this decision log

When a significant architectural choice is made:

1. assign the next decision ID;
2. describe the context;
3. record the selected option;
4. explain benefits and costs;
5. mark its status;
6. update the decision if it is superseded.

Do not rewrite history to make an old decision appear as if it never existed.

Instead:

```text
DD-010: Superseded by DD-022
```

This preserves the evolution of the project.

## Related pages

- [Architecture Overview](Architecture-Overview)
- [Dependency Injection and Puzzle Discovery](Dependency-Injection-and-Puzzle-Discovery)
- [Input System](Input-System)
- [Structured Logging](Structured-Logging)
- [Testing Strategy](Testing-Strategy)
- [CI and Pull Request Automation](CI-and-Pull-Request-Automation)