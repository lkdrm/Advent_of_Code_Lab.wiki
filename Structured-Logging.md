# Structured Logging

Advent of Code Lab uses structured logging to record diagnostic execution
events without mixing technical output with the interactive CLI.

The application logs named properties rather than building unstructured text
messages.

## Logging goals

The logging system must:

- record puzzle execution lifecycle events;
- preserve machine-readable properties;
- capture diagnostic exception details;
- keep personal puzzle input private;
- avoid polluting the Spectre.Console interface;
- write rolling local files;
- remain replaceable through `ILogger<T>`.

## Logging architecture

```mermaid
flowchart TD
    SERVICE["PuzzleExecutionService"]
    ABSTRACTION["ILogger&lt;PuzzleExecutionService&gt;"]
    PROVIDER["Serilog provider"]
    FORMATTER["Rendered compact JSON"]
    FILE["Logs/aoc-YYYYMMDD.json"]

    SERVICE --> ABSTRACTION
    ABSTRACTION --> PROVIDER
    PROVIDER --> FORMATTER
    FORMATTER --> FILE
```

`PuzzleExecutionService` depends on Microsoft logging abstractions.

It does not depend directly on:

- Serilog;
- a concrete file sink;
- a JSON formatter;
- a physical log directory.

`Aoc.Cli` selects and configures the concrete logging provider.

## Application logging abstraction

The execution service receives:

```csharp
ILogger<PuzzleExecutionService> logger
```

The generic category produces a source context similar to:

```text
Aoc.Application.Execution.PuzzleExecutionService
```

This makes it possible to identify which application component produced an
event.

## Source-generated logging

Execution events are declared in:

```text
Aoc.Application/Execution/PuzzleExecutionLog.cs
```

The class is:

```csharp
internal static partial class PuzzleExecutionLog
```

Each event uses `LoggerMessage`:

```csharp
[LoggerMessage(
    EventId = 1000,
    Level = LogLevel.Information,
    Message = "Starting puzzle {PuzzleId}, part {PuzzlePart}, using {InputKind} input.")]
internal static partial void ExecutionStarted(
    this ILogger<PuzzleExecutionService> logger,
    PuzzleId puzzleId,
    PuzzlePart puzzlePart,
    PuzzleInputKind inputKind);
```

The compiler generates the logging implementation.

This provides:

- strongly typed parameters;
- stable message templates;
- stable event identifiers;
- reusable extension methods;
- reduced runtime message-template processing;
- fewer avoidable logging allocations.

## Why `partial` is required

The method is declared without a body:

```csharp
internal static partial void ExecutionStarted(...);
```

The logging source generator creates the missing implementation during
compilation.

Both the class and method must therefore be `partial`.

The generated source becomes part of the compiled application but does not need
to be maintained manually.

## Execution events

| Event ID | Event name | Level | Meaning |
| ---: | --- | --- | --- |
| 1000 | `ExecutionStarted` | Information | A validated puzzle execution has started |
| 1001 | `PuzzlePartCompleted` | Information | One puzzle part completed successfully |
| 1002 | `ExecutionCancelled` | Information | Execution stopped because cancellation was requested |
| 1003 | `ExecutionFailed` | Error | Input loading or puzzle execution failed |

Event IDs are part of the diagnostic contract and should remain stable.

## Event 1000: execution started

Template:

```text
Starting puzzle {PuzzleId}, part {PuzzlePart}, using {InputKind} input.
```

Structured properties:

```text
PuzzleId
PuzzlePart
InputKind
```

The event is written after:

- cancellation validation;
- puzzle-part validation;
- input-kind validation;
- registered puzzle lookup.

It is written before input loading.

## Event 1001: puzzle part completed

Template:

```text
Completed puzzle {PuzzleId}, part {PuzzlePart}, in {DurationMilliseconds} ms.
```

Structured properties:

```text
PuzzleId
PuzzlePart
DurationMilliseconds
```

The event is written only after the solve method returns successfully.

When `Both` is selected, Part One and Part Two produce separate events and
separate durations.

## Event 1002: execution cancelled

Template:

```text
Cancelled puzzle {PuzzleId}, part {PuzzlePart}, using {InputKind} input.
```

The event is written when:

```csharp
OperationCanceledException
```

is caught and the supplied cancellation token has been requested.

The exception is then rethrown so the CLI can exit its menu loop correctly.

Cancellation is expected application behavior, so it uses the Information
level rather than Error.

## Event 1003: execution failed

Template:

```text
Failed puzzle {PuzzleId}, part {PuzzlePart}, using {InputKind} input.
```

The event uses the Error level and includes the caught exception.

The exception may contain:

- exception type;
- message;
- stack trace;
- source file and line information;
- inner exceptions;
- file-system diagnostic details.

After logging, the exception is rethrown.

The application service does not convert a failed execution into a successful
result.

## Structured properties

This message:

```csharp
_logger.ExecutionStarted(id, puzzlePart, inputKind);
```

does not produce only a formatted sentence.

It produces named values conceptually similar to:

```json
{
  "PuzzleId": "2015/Day 01",
  "PuzzlePart": "Both",
  "InputKind": "Personal"
}
```

Consumers can filter by properties without parsing the rendered message.

For example:

```text
PuzzleId = "2015/Day 01"
InputKind = "Personal"
EventId.Name = "ExecutionStarted"
```

## Why interpolation is avoided

Avoid:

```csharp
_logger.LogInformation(
    $"Starting puzzle {id}, part {puzzlePart}.");
```

String interpolation creates only formatted text before the logging provider
processes it.

Prefer structured templates:

```csharp
_logger.LogInformation(
    "Starting puzzle {PuzzleId}, part {PuzzlePart}.",
    id,
    puzzlePart);
```

The project goes one step further by using source-generated logging methods.

## Serilog configuration

The CLI creates the physical log directory relative to the executable:

```csharp
var logsRootPath = Path.Combine(
    AppContext.BaseDirectory,
    "Logs");

Directory.CreateDirectory(logsRootPath);
```

Serilog is configured in `Program.cs`:

```csharp
using var diagnosticLogger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .Enrich.FromLogContext()
    .WriteTo.File(
        formatter: new RenderedCompactJsonFormatter(),
        path: Path.Combine(logsRootPath, "aoc-.json"),
        rollingInterval: RollingInterval.Day,
        retainedFileCountLimit: 14,
        fileSizeLimitBytes: 5 * 1024 * 1024,
        rollOnFileSizeLimit: true)
    .CreateLogger();
```

The provider is connected to Microsoft logging:

```csharp
services.AddLogging(logging =>
{
    logging.ClearProviders();
    logging.AddSerilog(diagnosticLogger);
});
```

Application code continues to use `ILogger<T>`.

## Runtime location

For a Debug build:

```text
src/Aoc.Cli/bin/Debug/net10.0/Logs/
```

For a Release build:

```text
src/Aoc.Cli/bin/Release/net10.0/Logs/
```

A daily filename looks like:

```text
aoc-20260714.json
```

The location is based on `AppContext.BaseDirectory`, not the PowerShell working
directory.

## Rolling-file policy

| Setting | Value |
| --- | --- |
| Minimum level | Information |
| Format | Rendered compact JSON |
| Rolling interval | Daily |
| Maximum file size | 5 MB |
| Roll on size limit | Enabled |
| Retention | Latest 14 files |
| Git status | Ignored |

Rolling prevents one diagnostic file from growing forever.

Retention prevents old local logs from accumulating without limit.

## JSON Lines format

The log file contains one complete JSON object per line.

Conceptually:

```json
{"@t":"...","@m":"Starting puzzle ...","PuzzleId":"2015/Day 01"}
{"@t":"...","@m":"Completed puzzle ...","PuzzleId":"2015/Day 01"}
```

The file is not one large JSON array.

Compact JSON is intentional because it:

- reduces file size;
- supports streaming writes;
- allows processing one event at a time;
- is suitable for log collectors and command-line tools.

Adding `\n` or `\t` inside each event would make storage more readable for a
person but less compact. Formatting should happen when the file is inspected.

## Pretty-printing logs in PowerShell

From the repository root:

```powershell
$log = Get-ChildItem `
    .\src\Aoc.Cli\bin\Debug\net10.0\Logs\aoc-*.json |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1
```

Pretty-print every event:

```powershell
Get-Content $log.FullName | ForEach-Object {
    $_ |
        ConvertFrom-Json |
        ConvertTo-Json -Depth 10
}
```

Show only error events:

```powershell
Get-Content $log.FullName |
    ForEach-Object { $_ | ConvertFrom-Json } |
    Where-Object { $_.'@l' -eq "Error" } |
    ConvertTo-Json -Depth 10
```

Because every line is a separate JSON object, `ConvertFrom-Json` is applied to
each line independently.

## Example successful execution

A successful `Both` execution produces this lifecycle:

```text
ExecutionStarted
    PuzzleId: 2015/Day 01
    PuzzlePart: Both
    InputKind: Demo

PuzzlePartCompleted
    PuzzleId: 2015/Day 01
    PuzzlePart: PartOne
    DurationMilliseconds: ...

PuzzlePartCompleted
    PuzzleId: 2015/Day 01
    PuzzlePart: PartTwo
    DurationMilliseconds: ...
```

There is one start event and one completion event per executed part.

## Example failed execution

If a personal input file is missing:

```text
ExecutionStarted
ExecutionFailed
```

The failure event contains:

```text
PuzzleId
PuzzlePart
InputKind
Exception
Stack trace
SourceContext
EventId
```

The CLI displays a short user-friendly message while the log preserves the
technical details.

## Separation from CLI output

The CLI is designed for human interaction:

```text
Error: Input file was not found.
```

The log is designed for diagnosis:

```text
System.IO.FileNotFoundException
Expected full path
Application call stack
Structured puzzle context
```

The user should not need to read a stack trace during normal interaction.

The developer should still have enough information to diagnose the failure.

## Privacy rules

Logs must never contain:

- demo or personal input content;
- secrets;
- tokens;
- environment credentials;
- entire answers unless explicitly required;
- personal file contents.

Logging identifiers and file paths is acceptable for local diagnosis, but input
contents remain private.

Puzzle implementations do not receive a logger, which reduces the risk of
accidentally logging input from inside `DayXX`.

## Why puzzle classes do not log

A puzzle algorithm should remain equivalent to:

```text
input string → deterministic answer string
```

Adding logging dependencies to `DayXX` would:

- couple algorithms to infrastructure;
- complicate unit tests;
- encourage excessive per-character logging;
- make puzzle instances less reusable;
- mix algorithm details with application lifecycle events.

Execution logging belongs to `PuzzleExecutionService`.

## Exception ownership

`PuzzleExecutionService` logs application execution failures once and rethrows
them.

`MainConsoleMenu` displays the error but does not log it again.

This avoids duplicate error records for the same failure.

The CLI does not expose technical exception details for unexpected errors:

```text
An unexpected error occurred. Check the Logs directory for details.
```

## Testing approach

Tests should verify project behavior rather than test Microsoft logging or
Serilog internals.

Useful tests may verify that:

- execution succeeds with an injected logger;
- a null logger is rejected;
- failures are rethrown;
- cancellation remains cancellation;
- application behavior is unchanged when logging is enabled.

There is no need to test that Serilog itself can serialize JSON.

## Future exporter logging

The planned Markdown result exporter will need its own stable events for:

- successful result export;
- export cancellation, if supported;
- export failure.

Exporter events should:

- use unique event IDs;
- contain puzzle identifiers and output kind;
- never contain puzzle input;
- avoid hiding a successfully calculated answer;
- remain separate from puzzle-part completion events.

The final event names and IDs should be decided during exporter implementation.

## Common mistakes

### Logging interpolated strings

```csharp
_logger.LogInformation($"Completed {id}");
```

Use structured properties or source-generated methods instead.

### Using inconsistent property names

Avoid switching between:

```text
id
puzzleId
PuzzleID
Puzzle
```

Use the established names:

```text
PuzzleId
PuzzlePart
InputKind
DurationMilliseconds
```

### Logging the same exception in every layer

One application boundary should record the diagnostic exception.

Other layers should either handle it or rethrow it.

### Swallowing exceptions after logging

Logging does not make a failed operation successful.

```csharp
catch (Exception exception)
{
    _logger.ExecutionFailed(...);
    throw;
}
```

### Logging personal input

Never include the input string in a message template or exception.

### Calling Serilog directly from application code

Application services should depend on:

```csharp
ILogger<T>
```

Serilog remains a replaceable host configuration detail.

## Related pages

- [Architecture Overview](Architecture-Overview)
- [Execution Flow](Execution-Flow)
- [Input System](Input-System)
- [Testing Strategy](Testing-Strategy)
- [CI and Pull Request Automation](CI-and-Pull-Request-Automation)
- [Design Decisions](Design-Decisions)