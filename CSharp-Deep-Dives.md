# C# Deep Dives

This page explains the C# language and .NET concepts used throughout Advent of Code Lab.

The goal is not only to describe the syntax, but to explain why each construct was selected, what guarantee it provides, and where that guarantee stops.

## Concept map

| Concept | AoC Lab example | Main purpose |
| --- | --- | --- |
| Interface | `IPuzzle` | Define behavior without choosing an implementation |
| Class | `PuzzleMetadata` | Represent a reference-type object with identity and shared access |
| Record class | `PuzzlePartResult` | Reference type with value-based equality |
| `readonly record struct` | `PuzzleId` | Small immutable value with value-based equality |
| `sealed` | `Day03`, `PuzzleExecutionService` | Prevent unsupported inheritance |
| `readonly` field | `_inputProvider`, `_logger` | Prevent dependency reassignment after construction |
| Tuple | `(int X, int Y)` | Lightweight local composite value |
| `HashSet<T>` | Visited houses in Day 03 | Store unique values efficiently |
| `Dictionary<TKey,TValue>` | Puzzle lookup by `PuzzleId` | Fast key-based lookup and duplicate detection |
| `IEnumerable<T>` | Registered puzzles and parsed presents | Represent a sequence that can be enumerated |
| `IReadOnlyList<T>` | Constructor input for part results | Express an ordered, indexable collection contract |
| `Func<T,TResult>` | Selected puzzle-solving method | Pass behavior as a value |
| `async` and `Task<T>` | Input loading and execution orchestration | Avoid blocking during I/O |
| `CancellationToken` | `Ctrl+C` cancellation | Cooperative cancellation across layers |
| Pattern matching | Enum validation | Express allowed states clearly |
| Switch expression | Direction movement | Map one value to another concisely |
| Iterator and `yield return` | Day 02 parsing | Produce values lazily |
| Extension method | `AddYear2015Puzzles` | Add fluent behavior to an existing type |
| Nullable reference types | `string? Description` | Make possible null values explicit |
| XML documentation | Public classes and tests | Preserve intent close to the code |

## 1. Value types and reference types

C# types fall into two important categories.

### Value types

Examples:

- `int`;
- `bool`;
- enums;
- structs;
- tuples made only from value-type elements.

A value-type variable stores a value. Assigning it to another variable copies that value.

```csharp
var first = new PuzzleId(2015, 3);
var second = first;
```

`first` and `second` contain equal `PuzzleId` values, but neither variable points to a separately allocated identity that must be shared.

### Reference types

Examples:

- classes;
- interfaces;
- arrays;
- delegates;
- strings.

A reference-type variable stores a reference to an object.

```csharp
var first = new PuzzleMetadata(new PuzzleId(2015, 3), "Day 03");
var second = first;
```

Both variables refer to the same `PuzzleMetadata` object.

### Why the distinction matters

The distinction affects:

- copying;
- equality;
- mutation;
- allocation;
- nullability;
- API design.

Small domain identifiers often work well as value types. Larger service objects and collections usually work better as reference types.

## 2. Why `PuzzleId` is a `readonly record struct`

AoC Lab defines:

```csharp
public readonly record struct PuzzleId
{
    public int Year { get; }
    public int Day { get; }
}
```

This declaration combines three separate ideas.

### `struct`

`struct` makes `PuzzleId` a value type.

That matches the domain: `2015/Day 03` is a value, not an independently mutable entity.

Two identifiers containing the same year and day should be interchangeable.

### `record`

`record` generates value-based equality behavior.

```csharp
var first = new PuzzleId(2015, 3);
var second = new PuzzleId(2015, 3);

Assert.True(first == second);
```

This is important because `PuzzleId` is used as a dictionary key.

Without correct equality and hash-code behavior, looking up a puzzle with a newly created but equivalent identifier could fail.

### `readonly`

`readonly` prevents instance state from being modified after construction.

The year and day of an identifier should never change:

```text
2015/Day 03 must not later become 2024/Day 17.
```

Immutability makes the value safer as a dictionary key. Mutating a key after insertion could make it impossible to find in the dictionary's expected hash bucket.

### What `readonly` does not guarantee

`readonly` does not automatically validate values.

Validation still happens in the constructor:

```csharp
public PuzzleId(int year, int day)
{
    if (year < 2015)
    {
        throw new ArgumentOutOfRangeException(nameof(year));
    }

    if (day is < 1 or > 25)
    {
        throw new ArgumentOutOfRangeException(nameof(day));
    }

    Year = year;
    Day = day;
}
```

There is also an important struct limitation:

```csharp
var id = default(PuzzleId);
```

The default value contains `Year == 0` and `Day == 0` without calling the validating constructor.

Therefore, `readonly record struct` provides immutability and value equality, but it does not make invalid default values impossible.

This trade-off should be considered whenever a validated domain type is implemented as a struct.

## 3. `record class` versus ordinary class

`PuzzlePartResult` is declared as:

```csharp
public sealed record PuzzlePartResult
```

A record without the `struct` keyword is a reference type.

It still receives value-based equality semantics based on its data.

That is useful for result models because two results with the same part, answer, and duration represent the same logical data.

An ordinary class uses reference identity by default:

```csharp
new PuzzleMetadata(id, "Title") == new PuzzleMetadata(id, "Title")
```

This comparison is false unless equality is explicitly overridden, because the two variables refer to different objects.

Use a record when value-based data semantics are the intended default. Use an ordinary class when object identity or custom lifecycle behavior matters more.

## 4. Why classes are sometimes `sealed`

Examples:

```csharp
public sealed class Day03 : IPuzzle
public sealed class PuzzleExecutionService : IPuzzleExecutionService
public sealed record PuzzleRunResult
```

`sealed` prevents another class from inheriting from the type.

This is useful when:

- the type was not designed as a base class;
- constructors and invariants assume the exact implementation;
- overriding behavior would make execution unpredictable;
- composition through interfaces is preferred over inheritance.

Without `sealed`, this becomes possible:

```csharp
public class CustomDay03 : Day03
{
    // Replace or extend behavior in ways Day03 was not designed to support.
}
```

AoC Lab extends behavior by adding another `IPuzzle` implementation, not by inheriting from an existing Day class.

`sealed` is not automatically required for every class. It communicates that inheritance is not part of the supported design.

## 5. What `readonly` means on a field

`PuzzleExecutionService` contains:

```csharp
private readonly IPuzzleInputProvider _inputProvider;
private readonly ILogger<PuzzleExecutionService> _logger;
```

A `readonly` field can be assigned at declaration or inside a constructor. It cannot be reassigned afterward.

This protects the object's dependency configuration:

```text
The execution service keeps using the input provider and logger it received during construction.
```

However, `readonly` applies to the reference, not necessarily to the referenced object.

```csharp
private readonly List<string> _items = new();
```

This prevents `_items = anotherList`, but it does not prevent `_items.Add("value")`.

Therefore:

- `readonly` reference means the reference cannot change;
- immutable object means the object's observable state cannot change.

These are related but different guarantees.

## 6. Interfaces and dependency inversion

`IPuzzle` defines what every puzzle can do:

```csharp
public interface IPuzzle
{
    PuzzleMetadata Metadata { get; }
    string SolvePartOne(string input);
    string SolvePartTwo(string input);
}
```

The application service does not depend on `Day01`, `Day02`, or `Day03` directly. It depends on `IPuzzle`.

This produces several benefits:

- new Days can be added without changing the execution service;
- the CLI can display all implementations uniformly;
- tests can use fake puzzle implementations;
- assembly scanning can register implementations by convention;
- project layers depend on stable contracts.

An interface answers:

```text
What behavior is required?
```

A concrete class answers:

```text
How is that behavior implemented?
```

`IPuzzleInputProvider` applies the same idea to input loading. The application layer asks for input without knowing whether it comes from a file, memory, HTTP, or another source.

## 7. Constructor injection

Dependencies enter `PuzzleExecutionService` through its constructor:

```csharp
public PuzzleExecutionService(
    IEnumerable<IPuzzle> puzzles,
    IPuzzleInputProvider inputProvider,
    ILogger<PuzzleExecutionService> logger)
```

This is constructor injection.

The constructor states everything required to create a valid service.

Advantages:

- dependencies are explicit;
- the object cannot be created successfully without them;
- tests can provide controlled fakes;
- production composition stays in `Program.cs`;
- the service does not search a global container at runtime.

The class should not call `new FilePuzzleInputProvider(...)` internally because that would couple application behavior to one infrastructure implementation.

## 8. Generic types

C# generics allow one abstraction to work with different types while preserving compile-time safety.

Examples:

```csharp
IEnumerable<IPuzzle>
Dictionary<PuzzleId, IPuzzle>
HashSet<(int X, int Y)>
ILogger<PuzzleExecutionService>
Task<PuzzleRunResult>
```

In `Dictionary<PuzzleId, IPuzzle>`:

- `PuzzleId` is the key type;
- `IPuzzle` is the value type.

The compiler prevents inserting an unrelated key or value type.

Generic abstractions remove repeated code without giving up type safety.

## 9. Delegates and `Func<string, string>`

`ExecutePart` receives a puzzle method:

```csharp
private PuzzlePartResult ExecutePart(
    PuzzleId id,
    PuzzlePart puzzlePart,
    string input,
    Func<string, string> solve)
```

`Func<string, string>` means:

```text
A callable value that accepts one string and returns one string.
```

These method groups match that shape:

```csharp
puzzle.SolvePartOne
puzzle.SolvePartTwo
```

This lets `ExecutePart` reuse timing, logging, and result construction for either puzzle part.

Passing behavior as a value is more flexible than duplicating the same orchestration around two direct method calls.

## 10. Tuples for local composite values

Day 03 uses:

```csharp
var currentPosition = (X: 0, Y: 0);
```

This is a value tuple containing two named integer elements.

Benefits:

- very little ceremony;
- value-based equality;
- readable element names;
- suitable for local, small data.

It works naturally in a `HashSet`:

```csharp
var visitedHouses = new HashSet<(int X, int Y)>();
```

For a larger concept with validation, many operations, or public API meaning, a named type may be clearer than a tuple.

Use tuples for lightweight grouping, not as a replacement for every domain model.

## 11. Why Day 03 uses `HashSet<T>`

The question is not how many movements occurred. The question is how many unique houses were visited.

A `HashSet<T>` stores unique values:

```csharp
visitedHouses.Add(currentPosition);
```

Adding the same position again does not increase `Count`.

Average operations are approximately:

| Operation | Average complexity |
| --- | --- |
| Add | O(1) |
| Contains | O(1) |
| Count | O(1) |

Using a `List<T>` would require either repeated linear searches or a final distinct operation.

The collection should reflect the actual question the algorithm needs to answer.

## 12. Dictionaries and unique puzzle lookup

The execution service builds:

```csharp
var puzzleDictionary = new Dictionary<PuzzleId, IPuzzle>();
```

It registers entries with:

```csharp
if (!puzzleDictionary.TryAdd(puzzle.Metadata.Id, puzzle))
{
    throw new ArgumentException("A puzzle with this id is already registered.");
}
```

`TryAdd` performs insertion and duplicate detection in one operation.

Later:

```csharp
if (!_puzzles.TryGetValue(id, out var puzzle))
{
    throw new KeyNotFoundException(...);
}
```

`TryGetValue` performs one key lookup and provides the value when found.

It avoids a separate `ContainsKey` lookup followed by indexer access.

## 13. Collection interfaces express different guarantees

Common collection contracts include:

| Contract | Main guarantee |
| --- | --- |
| `IEnumerable<T>` | Values can be enumerated |
| `ICollection<T>` | Collection size and mutation operations |
| `IList<T>` | Ordered, indexable, mutable list |
| `IReadOnlyCollection<T>` | Enumerable with a count |
| `IReadOnlyList<T>` | Read-only count and indexed access |
| `IReadOnlyDictionary<TKey,TValue>` | Read-only key lookup |

Accept the weakest contract the method needs, and expose the strongest useful guarantee to callers.

`PuzzleRunResult` accepts an `IReadOnlyList<PuzzlePartResult>` because part results are ordered and already materialized.

It copies them:

```csharp
var results = partResults.ToArray();
```

and exposes a read-only wrapper:

```csharp
PartResults = Array.AsReadOnly(results);
```

This creates a snapshot. Later changes to the caller's original list cannot silently change the run result.

The current property type is `IEnumerable<PuzzlePartResult>`. It preserves enumeration but hides the stronger count and index guarantees of the stored read-only collection. Exposing `IReadOnlyList<PuzzlePartResult>` would communicate the model more precisely if callers need those guarantees.

## 14. Deferred execution and `yield return`

Day 02 parses presents with an iterator:

```csharp
private static IEnumerable<PresentsDimensions> ParsePresents(string input)
{
    var lines = input.Split(...);

    foreach (var line in lines)
    {
        yield return ParsePresentDimensions(line);
    }
}
```

`yield return` creates an iterator. Values are produced as the caller enumerates them.

The complete `PresentsDimensions` sequence is not stored in a second collection first.

Benefits:

- simple streaming-style code;
- reduced intermediate storage;
- separation between parsing and aggregation.

Important consequence: iterator code executes during enumeration, not necessarily when `ParsePresents` is called.

Repeated enumeration can repeat parsing work. Materialize with `ToArray()` or `ToList()` when a stable snapshot or multiple passes are required.

## 15. LINQ as collection transformation

AoC Lab uses LINQ operations such as:

```csharp
results.Any(static result => result is null)
results.Select(result => result.PuzzlePart)
results.Distinct()
availablePuzzles.OrderBy(...).ThenBy(...).ToArray()
```

LINQ expresses transformations declaratively:

```text
Select these values, remove duplicates, count the result.
```

It improves readability when the operation is naturally sequence-based.

Avoid long LINQ chains when a loop would make validation, early exit, or error reporting clearer.

The constructor of `PuzzleExecutionService` deliberately uses a loop because it needs precise null and duplicate checks while building a dictionary.

## 16. Pattern matching for allowed states

AoC Lab validates enums with:

```csharp
if (puzzlePart is not (PuzzlePart.PartOne or PuzzlePart.PartTwo or PuzzlePart.Both))
{
    throw new ArgumentOutOfRangeException(nameof(puzzlePart));
}
```

This uses:

- the `is not` pattern;
- the `or` pattern;
- named enum constants.

It directly describes the allowed set.

This matters because a C# enum variable can contain an undefined numeric value:

```csharp
var invalid = (PuzzlePart)999;
```

The enum type alone does not guarantee that the value is one of its declared members.

## 17. Switch statements and switch expressions

The execution service uses a switch statement because each branch performs actions:

```csharp
switch (puzzlePart)
{
    case PuzzlePart.PartOne:
        partResults.Add(...);
        break;

    case PuzzlePart.PartTwo:
        partResults.Add(...);
        break;
}
```

Day 03 uses a switch expression because each input maps to a value:

```csharp
return direction switch
{
    '^' => (currentPosition.X, currentPosition.Y + 1),
    'v' => (currentPosition.X, currentPosition.Y - 1),
    '>' => (currentPosition.X + 1, currentPosition.Y),
    '<' => (currentPosition.X - 1, currentPosition.Y),
    _ => currentPosition,
};
```

Use a switch expression when the goal is to calculate a value. Use a switch statement when branches perform multiple commands or control flow.

The `_` pattern is the fallback case.

## 18. `async`, `await`, and `Task<T>`

Input loading is asynchronous:

```csharp
Task<string> GetInputAsync(...)
```

Execution awaits it:

```csharp
var input = await _inputProvider.GetInputAsync(...);
```

`Task<string>` represents an operation that will eventually provide a string or fail with an exception.

`await` asynchronously waits for completion without expressing the workflow as nested callbacks.

The puzzle algorithms remain synchronous:

```csharp
string SolvePartOne(string input)
```

This separation is intentional:

- file reading is I/O-bound and benefits from asynchronous APIs;
- puzzle solving is CPU-bound and does not become faster merely by returning `Task`;
- the application service coordinates both kinds of work.

`async` does not automatically create a new thread. It primarily allows an operation to yield while awaiting incomplete asynchronous work.

## 19. Cooperative cancellation

`CancellationToken` carries a cancellation request through the call chain.

The CLI creates a `CancellationTokenSource`:

```csharp
using var cts = new CancellationTokenSource();
```

`Ctrl+C` requests cancellation:

```csharp
Console.CancelKeyPress += (_, eventArgs) =>
{
    eventArgs.Cancel = true;
    cts.Cancel();
};
```

The token is passed into execution and input loading.

```csharp
cancellationToken.ThrowIfCancellationRequested();
```

Cancellation is cooperative:

- the source requests cancellation;
- receiving code observes the token;
- receiving code stops at a safe point;
- `OperationCanceledException` communicates cancellation.

Calling `Cancel()` does not forcibly terminate arbitrary code.

## 20. Exception filters and rethrowing

The execution service distinguishes cancellation from failure:

```csharp
catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested)
{
    _logger.ExecutionCancelled(...);
    throw;
}
catch (Exception exception)
{
    _logger.ExecutionFailed(..., exception);
    throw;
}
```

The `when` clause is an exception filter. This catch applies only when the provided token actually requested cancellation.

`throw;` preserves the original exception and stack trace.

This differs from:

```csharp
throw exception;
```

which can reset important stack-trace context.

The application service logs and rethrows because it owns execution diagnostics but does not own the final user-interface response.

## 21. Guard clauses and fail-fast validation

Examples:

```csharp
ArgumentNullException.ThrowIfNull(logger);
ArgumentException.ThrowIfNullOrWhiteSpace(input);
```

Guard clauses reject invalid state near the public boundary.

Benefits:

- failures occur close to the real cause;
- exception parameter names are consistent;
- the rest of the method can assume valid inputs;
- tests can document the contract.

Validation should protect real invariants. Excessive validation can reject legitimate inputs or duplicate checks already guaranteed by a lower layer.

## 22. Nullable reference types

The project enables nullable reference analysis.

```csharp
public string? Description { get; }
```

The `?` communicates that `Description` may be null.

```csharp
public string Title { get; }
```

This communicates that `Title` should not be null after construction.

The compiler warns about flows that may dereference null, but runtime validation remains necessary at public boundaries.

In tests:

```csharp
_puzzle.SolvePartOne(null!)
```

The null-forgiving operator `!` tells the compiler to suppress the warning. It does not change the runtime value. The method still receives null and should throw.

Use `!` only when the programmer intentionally knows more than the compiler, especially in negative tests. It is not a runtime null check.

## 23. Static members

Examples:

```csharp
private static IEnumerable<PresentsDimensions> ParsePresents(string input)
private static (int X, int Y) Move(...)
```

A static method does not depend on instance state.

Marking a helper static communicates:

```text
This calculation depends only on its parameters and other static members.
```

This makes accidental access to mutable instance fields impossible.

A static class is different: it cannot be instantiated and cannot be used as a generic type argument. That is why an assembly marker used with `FromAssemblyOf<T>()` must be a non-static type.

## 24. Extension methods

AoC Lab registers services with calls such as:

```csharp
services.AddYear2015Puzzles();
services.AddApplication();
```

These are extension methods.

Basic shape:

```csharp
public static IServiceCollection AddYear2015Puzzles(
    this IServiceCollection services)
```

The `this` modifier on the first parameter allows method-call syntax on `IServiceCollection`.

Extension methods do not modify the original interface definition. They provide discoverable fluent configuration around it.

## 25. Lambdas, method groups, and event handlers

Lambda:

```csharp
registration => registration.ServiceType == typeof(IPuzzle)
```

Static lambda:

```csharp
static result => result is null
```

The `static` modifier prevents the lambda from capturing local variables or instance state.

Method group:

```csharp
puzzle.SolvePartOne
```

Event-handler lambda:

```csharp
Console.CancelKeyPress += (_, eventArgs) =>
{
    eventArgs.Cancel = true;
    cts.Cancel();
};
```

The `_` parameter is intentionally unused.

These forms all create delegate-compatible behavior, but they communicate different intent.

## 26. `using` and deterministic disposal

Program startup contains:

```csharp
using var cts = new CancellationTokenSource();
using var diagnosticLogger = new LoggerConfiguration().CreateLogger();
using var serviceProvider = services.BuildServiceProvider();
```

`using var` ensures `Dispose()` is called when the containing scope ends.

This is deterministic cleanup for resources such as:

- log sinks;
- service-provider scopes;
- cancellation infrastructure;
- files and streams.

Garbage collection manages memory, but it does not replace timely disposal of operating-system or framework resources.

## 27. Top-level statements

`Program.cs` does not declare an explicit `Program` class or `Main` method.

Modern C# top-level statements let startup code appear directly in the file:

```csharp
var services = new ServiceCollection();
// Configure application.
await MainConsoleMenu.ExecuteMenuAsync(...);
```

The compiler generates the entry-point structure.

Top-level statements work well for a small composition root. As startup complexity grows, configuration can be extracted into named methods without changing the application architecture.

## 28. Dependency-injection lifetimes

AoC puzzle implementations use singleton lifetime:

```csharp
.WithSingletonLifetime()
```

Common lifetimes are:

| Lifetime | Meaning |
| --- | --- |
| Singleton | One instance for the service provider |
| Scoped | One instance per created scope |
| Transient | A new instance for each resolution |

Singleton works for puzzle classes because they are designed to be stateless.

If a puzzle stored mutable per-run state, singleton lifetime could cause data leakage or concurrency problems.

The lifetime decision and class design must agree.

## 29. Assembly scanning and reflection

Scrutor scans the year assembly:

```csharp
services.Scan(scan => scan
    .FromAssemblyOf<Year2015AssemblyMarker>()
    .AddClasses(classes => classes.AssignableTo<IPuzzle>())
    .As<IPuzzle>()
    .WithSingletonLifetime());
```

The runtime inspects types in the selected assembly and registers public concrete implementations matching the convention.

Benefits:

- no manual registration for each Day;
- fewer merge conflicts in a central registration list;
- new implementations follow one consistent rule.

Trade-offs:

- registration is less explicit at the call site;
- class visibility and assembly placement become important;
- convention tests are needed;
- reflection adds startup work, though it is negligible for this project size.

## 30. Immutability and defensive copies

`PuzzleRunResult` copies incoming results:

```csharp
var results = partResults.ToArray();
PartResults = Array.AsReadOnly(results);
```

Why not store the caller's list directly?

```csharp
var source = new List<PuzzlePartResult> { firstResult };
var run = new PuzzleRunResult(metadata, inputKind, source);
source.Clear();
```

Without a copy, the already-created `run` could unexpectedly become empty.

A defensive copy separates the model's state from later caller mutations.

Immutability is not only about get-only properties. It also requires controlling references to mutable collections.

## 31. Complexity is part of code design

Correct output is necessary, but algorithmic cost also matters.

Examples:

| Operation | Complexity |
| --- | --- |
| Process every input character once | O(n) |
| Insert or check a hash-set position | Average O(1) |
| Store all unique positions | O(u), where `u` is unique positions |
| Dictionary puzzle lookup | Average O(1) |
| Sort registered puzzles | O(p log p), where `p` is puzzle count |

AoC often accepts brute-force algorithms, but the implementation should still explain why the expected search space is practical.

Choose data structures based on required operations, not habit.

## 32. XML documentation versus ordinary comments

XML documentation describes a public contract:

```csharp
/// <summary>
/// Calculates how many unique houses receive at least one present.
/// </summary>
```

It can appear in IDE IntelliSense and documentation tooling.

Ordinary comments explain a local decision:

```csharp
// Santa moves on even indexes; Robo-Santa moves on odd indexes.
```

Good comments explain why, constraints, or non-obvious intent.

Avoid comments that merely repeat syntax:

```csharp
// Increment i.
i++;
```

AoC Lab requires documentation for every completed Day class and its tests because preserving the learning reasoning is a project goal.

## 33. Common misunderstandings

### `readonly` means completely immutable

False. A readonly reference can still point to a mutable object.

### `async` means run on another thread

False. `async` primarily enables non-blocking waits through tasks.

### An enum can contain only declared values

False. Numeric casts can create undefined enum values.

### `IEnumerable<T>` means a collection is already stored

False. It may represent deferred computation, a generator, or a collection.

### `record` means value type

False. `record` is a reference type unless declared as `record struct`.

### `sealed` is required for dependency injection

False. It is a design choice that prevents inheritance.

### The null-forgiving operator validates null

False. `!` only suppresses compiler analysis.

### A passing test always validates the intended code

False. A copied test can instantiate the wrong class and remain green.

## 34. Practical decision guide

Use a `readonly record struct` when:

- the concept is a small value;
- value equality is correct;
- it should be immutable;
- default-value limitations are understood.

Use a sealed record class when:

- the model is reference-based data;
- value equality is useful;
- inheritance is not supported.

Use an interface when:

- multiple implementations are expected;
- layers need a stable contract;
- tests need substitutes;
- creation should be separated from use.

Use `HashSet<T>` when:

- uniqueness or fast membership checks are central.

Use `Dictionary<TKey,TValue>` when:

- values must be retrieved by a unique key.

Use `async` when:

- the method awaits asynchronous I/O or another genuinely asynchronous operation.

Use a synchronous method when:

- the work is a direct CPU calculation with no asynchronous dependency.

Use `sealed` when:

- the type is complete and not designed for inheritance.

Use a static helper when:

- behavior depends only on parameters and has no instance state.

## Suggested learning exercises

1. Create two equal `PuzzleId` values and compare them.
2. Inspect the value of `default(PuzzleId)`.
3. Remove `readonly` from a local experimental struct and observe what mutation becomes possible.
4. Replace Day 03's `HashSet` with a `List` and compare the required code.
5. Pass `SolvePartOne` into a method accepting `Func<string, string>`.
6. Create a lazy iterator with `yield return` and observe when it executes.
7. Cancel a file-loading operation through a `CancellationTokenSource`.
8. Compare `throw;` and `throw exception;` stack traces in a small test.
9. Mutate an original list after constructing a defensive-copy result model.
10. Cast `999` to `PuzzlePart` and verify why explicit enum validation exists.

## Related pages

- [[Architecture Overview]] — how the projects and types fit together.
- [[Execution Flow]] — how these language features participate in one run.
- [[Dependency Injection and Puzzle Discovery]] — interfaces, lifetimes, and scanning.
- [[Input System]] — asynchronous I/O and path isolation.
- [[Structured Logging]] — typed log events and exception flow.
- [[Testing Strategy]] — how contracts and edge cases are verified.
- [[Puzzle Algorithm Notes]] — algorithms and data-structure choices by Day.
