# Dependency Injection and Puzzle Discovery

Advent of Code Lab uses dependency injection to assemble the application
without making individual layers responsible for constructing their own
dependencies.

Puzzle implementations are discovered automatically through assembly scanning.

## What dependency injection means

Without dependency injection, a class could construct its dependencies directly:

```csharp
var inputProvider = new FilePuzzleInputProvider(path);
var executionService = new PuzzleExecutionService(
    puzzles,
    inputProvider,
    logger);
```

This couples object creation to application behavior.

With dependency injection:

1. services are registered in a central location;
2. constructors declare what they require;
3. the service provider creates the complete object graph.

```csharp
var executionService =
    serviceProvider.GetRequiredService<IPuzzleExecutionService>();
```

The consuming code depends on an abstraction rather than a concrete constructor.

## Composition root

`Aoc.Cli/Program.cs` is the composition root.

It is the only place that needs to understand how the complete executable
application is assembled.

```csharp
var services = new ServiceCollection();

services.AddSingleton<IPuzzleInputProvider>(
    _ => new FilePuzzleInputProvider(inputsRootPath));

services.AddYear2015Puzzles();
services.AddApplication();

services.AddLogging(logging =>
{
    logging.ClearProviders();
    logging.AddSerilog(diagnosticLogger);
});
```

After all registrations are complete:

```csharp
using var serviceProvider = services.BuildServiceProvider();
```

Application behavior should not call `BuildServiceProvider` elsewhere.

## Current registrations

| Service | Implementation | Lifetime |
| --- | --- | --- |
| `IPuzzleInputProvider` | `FilePuzzleInputProvider` | Singleton |
| `IPuzzleExecutionService` | `PuzzleExecutionService` | Singleton |
| `IPuzzle` | `Day01`, `Day02`, `Day03`, future days | Singleton |
| `ILogger<T>` | Microsoft logging backed by Serilog | Managed by logging infrastructure |

Registration is split by responsibility:

- `Program.cs` configures host-specific infrastructure;
- `AddApplication()` registers application services;
- `AddYear2015Puzzles()` registers puzzle implementations;
- logging configuration remains in the executable host.

## Constructor injection

`PuzzleExecutionService` declares its dependencies through its constructor:

```csharp
public PuzzleExecutionService(
    IEnumerable<IPuzzle> puzzles,
    IPuzzleInputProvider inputProvider,
    ILogger<PuzzleExecutionService> logger)
```

The DI container supplies:

- every registered `IPuzzle`;
- the configured input provider;
- the correctly typed logger.

The service does not know where those objects were registered.

## Puzzle dictionary

The execution service converts the injected puzzle collection into a dictionary:

```csharp
private readonly IReadOnlyDictionary<PuzzleId, IPuzzle> _puzzles;
```

The constructor rejects:

- a missing puzzle collection;
- an empty collection;
- null puzzle entries;
- duplicate puzzle identifiers;
- a missing input provider;
- a missing logger.

The dictionary provides efficient puzzle lookup:

```csharp
_puzzles.TryGetValue(id, out var puzzle)
```

The lookup depends on `PuzzleId`, not on class names such as `Day01`.

## Previous manual registration

Puzzle implementations were originally registered manually:

```csharp
services.AddSingleton<IPuzzle, Day01>();
services.AddSingleton<IPuzzle, Day02>();
services.AddSingleton<IPuzzle, Day03>();
```

This works, but every new puzzle requires modifying registration code.

Forgetting one line produces a valid build but prevents the new puzzle from
appearing in the CLI.

The registration list also grows continuously as more years and days are added.

## Convention-based registration

The project now uses Scrutor to scan one targeted assembly:

```csharp
services.Scan(scan => scan
    .FromAssemblyOf<Year2015AssemblyMarker>()
    .AddClasses(classes => classes.AssignableTo<IPuzzle>())
    .As<IPuzzle>()
    .WithSingletonLifetime());
```

The registration convention is:

> Every public, non-abstract class in the Advent of Code 2015 assembly that
> implements `IPuzzle` is a puzzle implementation.

This is equivalent to generating an `AddSingleton<IPuzzle, DayXX>()`
registration for every matching class.

## Assembly marker

The marker identifies which assembly Scrutor must inspect:

```csharp
internal class Year2015AssemblyMarker
{
}
```

Scrutor uses:

```csharp
typeof(Year2015AssemblyMarker).Assembly
```

conceptually to locate `Aoc.Year2015.dll`.

The marker:

- is not registered in dependency injection;
- is never instantiated;
- does not implement `IPuzzle`;
- contains no application behavior;
- avoids coupling assembly selection to a particular puzzle day.

The marker can be made `sealed` to express that it is not intended for
inheritance:

```csharp
internal sealed class Year2015AssemblyMarker
{
}
```

It should not be static because it is supplied as a generic type argument to
`FromAssemblyOf<T>()`.

## Why no `[Puzzle]` attribute is required

An attribute-based design could look like this:

```csharp
[Puzzle]
public sealed class Day04 : IPuzzle
```

However, `IPuzzle` already identifies the class as a puzzle implementation.

Requiring both would duplicate the same decision:

```text
[Puzzle] attribute
        +
IPuzzle implementation
```

That creates additional failure cases:

- `IPuzzle` is implemented but the attribute is forgotten;
- the attribute is present but `IPuzzle` is not implemented;
- attribute metadata disagrees with `PuzzleMetadata`.

The current convention needs only one declaration:

```csharp
public sealed class Day04 : IPuzzle
```

An attribute would become useful only if some `IPuzzle` implementations needed
to be excluded, disabled, categorized, or discovered without being instantiated.

## Scrutor filtering

The scan has four important stages.

### 1. Select the assembly

```csharp
.FromAssemblyOf<Year2015AssemblyMarker>()
```

Only `Aoc.Year2015` is scanned. The complete application and test assemblies are
not scanned.

### 2. Select matching classes

```csharp
.AddClasses(classes => classes.AssignableTo<IPuzzle>())
```

Scrutor starts with public, non-abstract classes and keeps those assignable to
`IPuzzle`.

### 3. Select the service abstraction

```csharp
.As<IPuzzle>()
```

Classes are resolved through `IPuzzle`, not through concrete `DayXX` types.

### 4. Select the lifetime

```csharp
.WithSingletonLifetime()
```

The service provider creates one instance of each discovered puzzle.

## Why puzzles are singletons

Current puzzle implementations:

- contain no mutable execution state;
- receive all input through method parameters;
- return answers directly;
- do not store user input;
- do not own disposable resources.

Therefore, one instance can safely serve multiple executions.

If a future puzzle stores mutable request-specific state, that design should be
corrected or its lifetime reconsidered.

Puzzle algorithms should preferably remain stateless.

## Resolving all puzzles

After building the provider, the CLI resolves every registered implementation:

```csharp
var availablePuzzles = serviceProvider
    .GetServices<IPuzzle>()
    .OrderBy(puzzle => puzzle.Metadata.Id.Year)
    .ThenBy(puzzle => puzzle.Metadata.Id.Day)
    .ToArray();
```

`GetServices<IPuzzle>()` is important.

Using:

```csharp
GetRequiredService<IPuzzle>()
```

would return only one registration rather than the complete puzzle collection.

The resolved puzzles are sorted by year and day before being displayed.

## Adding Day04

To participate in automatic discovery, `Day04` must be:

- public;
- concrete;
- non-abstract;
- an implementation of `IPuzzle`;
- located in the `Aoc.Year2015` assembly;
- assigned a unique `PuzzleId`.

```csharp
public sealed class Day04 : IPuzzle
{
    public PuzzleMetadata Metadata { get; } = ...;

    public string SolvePartOne(string input)
    {
        ...
    }

    public string SolvePartTwo(string input)
    {
        ...
    }
}
```

No change is required in:

- `Program.cs`;
- `DependencyInjection.cs`;
- `MainConsoleMenu`;
- `PuzzleExecutionService`.

## Registration tests

`DependencyInjectionTests` protects the convention.

The tests verify that:

1. every public concrete `IPuzzle` type is registered;
2. every implementation is registered exactly once;
3. registrations use singleton lifetime;
4. registered puzzles have unique identifiers;
5. a null `IServiceCollection` is rejected.

This prevents assembly scanning from silently becoming incomplete.

When `Day04` is added, the reflection-based test automatically includes it in
the expected puzzle types.

## Common mistakes

### Making a puzzle internal

```csharp
internal sealed class Day04 : IPuzzle
```

Scrutor scans public classes by default, so this class would not be discovered.

### Registering the concrete type only

```csharp
.AsSelf()
```

The CLI resolves `IEnumerable<IPuzzle>`, so puzzles must be registered as
`IPuzzle`.

### Keeping manual and automatic registration together

```csharp
services.AddSingleton<IPuzzle, Day04>();
services.AddYear2015Puzzles();
```

This registers `Day04` twice and causes a duplicate puzzle identifier.

### Scanning every application assembly

Broad scanning can register unrelated classes accidentally.

The assembly marker intentionally limits discovery to `Aoc.Year2015`.

### Adding mutable state to singleton puzzles

Puzzle instances are reused. Execution-specific data must remain in method-local
variables.

## Supporting another year

A future project such as `Aoc.Year2016` can define its own:

- assembly marker;
- puzzle implementations;
- `AddYear2016Puzzles()` extension;
- targeted Scrutor scan.

Each year remains independently discoverable without scanning unrelated
assemblies.

## Related pages

- [Architecture Overview](Architecture-Overview)
- [Execution Flow](Execution-Flow)
- [Adding a New Puzzle](Adding-a-New-Puzzle)
- [Testing Strategy](Testing-Strategy)
- [Design Decisions](Design-Decisions)