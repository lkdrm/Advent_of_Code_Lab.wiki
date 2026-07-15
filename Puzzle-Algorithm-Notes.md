# Puzzle Algorithm Notes

This page records the algorithmic reasoning behind completed Advent of Code puzzles in Advent of Code Lab.

It focuses on state, data structures, invariants, complexity, trade-offs, and reusable problem-solving patterns rather than only preserving final code.

## Current puzzle map

| Day | Puzzle | Core algorithm | Main data structure | Time | Extra space |
| ---: | --- | --- | --- | --- | --- |
| 01 | Not Quite Lisp | Sequential state update and early exit | Integer counter | O(n) | O(1) |
| 02 | I Was Told There Would Be No Math | Parse, transform, and aggregate | Immutable dimension value | O(n) | O(n) with current line splitting |
| 03 | Perfectly Spherical Houses in a Vacuum | Grid traversal and uniqueness tracking | `HashSet<(int X, int Y)>` | Average O(n) | O(u) |

Where:

- `n` is the number of input items processed;
- `u` is the number of unique visited positions.

## General problem-solving workflow

For each puzzle, answer these questions before coding:

1. What is the smallest useful representation of the input?
2. What state changes after processing one input item?
3. What must remain true after every iteration?
4. Is the final answer a total, a position, a minimum, a maximum, or a count of unique values?
5. Can Part Two reuse the same parser or state transition?
6. Which data structure makes the required operation efficient?
7. Can the algorithm stop early?
8. What assumptions does the official input guarantee?
9. What validation belongs to the public method contract?
10. What is the time and space complexity?

The best algorithm is usually easier to find after the state and required operations are explicit.

# Day 01 — Not Quite Lisp

Official puzzle: [Advent of Code 2015 Day 01](https://adventofcode.com/2015/day/1)

## Problem model

The input is a sequence of instructions:

```text
(  means move up one floor
)  means move down one floor
```

The story can therefore be reduced to a running integer:

```text
floor = floor + change
```

The algorithm does not need a tree, stack, or collection of previous floors.

## State transition

The current implementation maps each character with a switch expression:

```csharp
private static int GetFloorChange(char character) =>
    character switch
    {
        '(' => 1,
        ')' => -1,
        _ => 0,
    };
```

This isolates the meaning of one input symbol from the iteration logic.

The state transition is:

```text
nextFloor = currentFloor + GetFloorChange(character)
```

## Part One

Part One asks for the final floor after the complete sequence.

Pseudocode:

```text
floor = 0

for each instruction:
    floor += change represented by instruction

return floor
```

Only the current floor is required.

### Loop invariant

After processing the first `k` instructions:

```text
floor equals the total effect of instructions 1 through k
```

When all instructions have been processed, the invariant directly gives the final answer.

## Part Two

Part Two asks for the first position where the running floor becomes `-1`.

Pseudocode:

```text
floor = 0

for index from 0 to instructionCount - 1:
    floor += change represented by instructions[index]

    if floor == -1:
        return index + 1
```

The algorithm stops immediately after the first match.

This is an early-exit search.

## Why `index + 1` is required

C# strings use zero-based indexes:

```text
first character  -> index 0
second character -> index 1
```

The puzzle asks for a one-based position:

```text
first character  -> position 1
second character -> position 2
```

Therefore:

```csharp
return (index + 1).ToString();
```

Confusing index and position is a common off-by-one error.

## Complexity

### Part One

- Time: O(n)
- Extra space: O(1)

Every character is inspected once, and only one integer state is stored.

### Part Two

- Worst-case time: O(n)
- Best-case time: O(1)
- Extra space: O(1)

The search may stop after the first instruction or continue through the full input.

## Why a stack is unnecessary

Parentheses often suggest a stack because balanced-parentheses problems need nesting information.

This puzzle does not ask whether parentheses are structurally balanced. Each symbol independently changes a numeric state.

Using a stack would preserve information that the answer never needs.

## Current polish observation

Part Two currently calls `input.Trim()` inside the loop while using `input.Length` as the loop boundary.

Recommended shape:

```csharp
var instructions = input.Trim();

for (var index = 0; index < instructions.Length; index++)
{
    floor += GetFloorChange(instructions[index]);
}
```

This:

- avoids repeating the trim operation;
- ensures the indexed string and loop length refer to the same value;
- prevents a possible range error when surrounding whitespace exists.

This is a code-polish item, not a change to the algorithm itself.

## Day 01 reusable lessons

- Reduce story instructions to numeric state changes.
- Keep only state required by the answer.
- Stop immediately when searching for the first occurrence.
- Distinguish zero-based indexes from one-based positions.
- Do not choose a data structure merely because the input resembles another familiar problem.

# Day 02 — I Was Told There Would Be No Math

Official puzzle: [Advent of Code 2015 Day 02](https://adventofcode.com/2015/day/2)

## Problem model

Each input line describes one rectangular present:

```text
length x width x height
```

Example shape:

```text
2x3x4
```

The processing pipeline is:

```mermaid
flowchart LR
    A[Input lines] --> B[Parse dimensions]
    B --> C[Calculate one present]
    C --> D[Add to total]
```

The same parsed dimensions are useful for both puzzle parts.

## Domain value

The implementation represents one present as:

```csharp
private readonly record struct PresentsDimensions(
    int Length,
    int Width,
    int Height)
```

This is a good local domain value because:

- it groups the three related dimensions;
- names are clearer than raw array indexes;
- it is immutable;
- value equality is available;
- calculation methods can live beside the data.

## Parsing pipeline

The input is split into non-empty trimmed lines:

```csharp
input.Split(
    '\n',
    StringSplitOptions.RemoveEmptyEntries |
    StringSplitOptions.TrimEntries)
```

Each line is split on `x`:

```csharp
var values = line.Split('x', StringSplitOptions.TrimEntries);
```

The three values become integers and then a `PresentsDimensions` value.

Separating parsing from calculation makes the mathematical methods easier to read and test through the public puzzle behavior.

## Part One geometry

For dimensions `L`, `W`, and `H`, the three face areas are:

```text
LW
WH
HL
```

Surface area:

```text
2LW + 2WH + 2HL
```

Slack is the smallest face area:

```text
min(LW, WH, HL)
```

Total paper for one present:

```text
2(LW + WH + HL) + min(LW, WH, HL)
```

The implementation calculates each face once and reuses the values.

## Part Two geometry

Ribbon has two components.

### Smallest perimeter

The three candidate perimeters are:

```text
2(L + W)
2(W + H)
2(H + L)
```

Choose the smallest.

### Bow

The bow length equals the volume:

```text
L × W × H
```

Total ribbon for one present:

```text
min(2(L + W), 2(W + H), 2(H + L)) + LWH
```

## Aggregation

The complete answer is the sum of individual present requirements:

```text
total = 0

for each present:
    total += requirement for present
```

This is a map-and-reduce pattern:

1. map one parsed present to its required material;
2. reduce all material values into a total.

The current implementation expresses the reduction with an explicit loop, which keeps the domain operation visible.

## Complexity

Let:

- `n` be the number of presents;
- `m` be the total number of input characters.

Current behavior:

- Time: O(m), commonly described as O(n) when each line has bounded length
- Extra space: O(m) because `Split` creates strings and arrays

The calculations for one present are O(1).

For Advent of Code input sizes, the clarity of `Split` is more important than building a custom allocation-free parser.

## Parsing assumptions

The current parser assumes every non-empty line contains:

- exactly three components;
- the `x` separator;
- valid integers;
- usable dimension values.

Malformed input may cause:

- `IndexOutOfRangeException`;
- `FormatException`;
- `OverflowException`.

This can be acceptable for trusted Advent of Code input, but the contract should be deliberate.

If the application later accepts arbitrary uploaded input, explicit parsing with `TryParse` and domain-specific errors would become more valuable.

## Current validation question

The public methods reject null, empty, and whitespace input.

The current dimension value does not explicitly reject zero or negative dimensions.

Possible policies:

1. trust official input after syntactic parsing;
2. validate that all dimensions are positive;
3. return a detailed parse result for user-supplied input.

The chosen policy should be documented and tested consistently rather than added differently to individual methods.

## Day 02 reusable lessons

- Turn raw strings into named domain values before calculation.
- Keep parsing separate from mathematical logic.
- Compute shared intermediate values once.
- Express Part One and Part Two as operations on the same parsed model.
- Document whether input is trusted or validated defensively.
- Prefer clarity before micro-optimizing small AoC inputs.

# Day 03 — Perfectly Spherical Houses in a Vacuum

Official puzzle: [Advent of Code 2015 Day 03](https://adventofcode.com/2015/day/3)

## Problem model

The input describes movement on a two-dimensional integer grid:

| Direction | Coordinate change |
| --- | --- |
| `^` | `(X, Y + 1)` |
| `v` | `(X, Y - 1)` |
| `>` | `(X + 1, Y)` |
| `<` | `(X - 1, Y)` |

The starting house is:

```text
(0, 0)
```

The answer is the number of unique coordinates visited.

## Coordinate representation

The implementation uses a named tuple:

```csharp
(int X, int Y)
```

This provides:

- readable coordinate access;
- value-based equality;
- a suitable hash code;
- no need for a separate public class.

Because tuple equality compares both elements, it works correctly as a `HashSet` value.

## Movement transition

The `Move` helper maps one direction to one new coordinate:

```csharp
private static (int X, int Y) Move(
    (int X, int Y) currentPosition,
    char direction) =>
    direction switch
    {
        '^' => (currentPosition.X, currentPosition.Y + 1),
        'v' => (currentPosition.X, currentPosition.Y - 1),
        '>' => (currentPosition.X + 1, currentPosition.Y),
        '<' => (currentPosition.X - 1, currentPosition.Y),
        _ => currentPosition,
    };
```

The helper is pure:

- it depends only on its arguments;
- it does not mutate external state;
- the same inputs produce the same output.

## Why a `HashSet` is the central structure

The puzzle asks for uniqueness.

```csharp
var visitedHouses = new HashSet<(int X, int Y)>
{
    currentPosition,
};
```

The starting house is inserted before any movement because it receives a present immediately.

Each new position is added:

```csharp
visitedHouses.Add(currentPosition);
```

Revisiting a coordinate does not increase the set count.

At the end:

```csharp
return visitedHouses.Count.ToString();
```

No separate duplicate-removal pass is required.

## Part One

Part One tracks one position.

Pseudocode:

```text
position = (0, 0)
visited = set containing position

for each direction:
    position = move(position, direction)
    add position to visited

return count of visited
```

### Loop invariant

After processing the first `k` directions:

- `position` is Santa's coordinate after those directions;
- `visited` contains every coordinate Santa occupied from the start through step `k`.

Therefore, after the complete input, `visited.Count` is the required answer.

## Part Two

Part Two has two independent current positions:

```text
Santa position
Robo-Santa position
```

Both share one visited set because the answer counts houses visited by either participant.

The direction index assigns turns:

```text
even index -> Santa
odd index  -> Robo-Santa
```

Pseudocode:

```text
santa = (0, 0)
robo = (0, 0)
visited = set containing (0, 0)

for index from 0 to directions length - 1:
    if index is even:
        santa = move(santa, directions[index])
        add santa to visited
    else:
        robo = move(robo, directions[index])
        add robo to visited

return count of visited
```

## Why parity works

The remainder operator determines whose turn it is:

```csharp
index % 2 == 0
```

Sequence:

| Index | One-based instruction | Actor |
| ---: | ---: | --- |
| 0 | 1 | Santa |
| 1 | 2 | Robo-Santa |
| 2 | 3 | Santa |
| 3 | 4 | Robo-Santa |

An alternative design could store positions in an array and select `positions[index % 2]`. The explicit two-variable version is easier to read for exactly two actors.

## Complexity

### Part One

- Average time: O(n)
- Extra space: O(u)

### Part Two

- Average time: O(n)
- Extra space: O(u)

Each direction causes one movement and one average O(1) set insertion.

The maximum number of unique houses is `n + 1`, including the starting house.

## Unknown-direction policy

The fallback branch currently keeps the same position:

```csharp
_ => currentPosition
```

This silently ignores unknown characters.

Possible policies are:

1. trust official input and ignore unexpected characters;
2. throw a format exception for unsupported directions;
3. ignore only known whitespace while rejecting other characters.

The correct choice depends on whether the method is designed only for trusted AoC input or for arbitrary external input.

Whichever policy is chosen should be documented and tested.

## Current test-polish observation

The current Day 03 null test for Part Two constructs `Day02` instead of testing the `Day03` instance.

The test remains green because both classes reject null, but it does not verify the intended implementation.

The correction is to call:

```csharp
_puzzle.SolvePartTwo(null!)
```

This illustrates an important principle:

```text
A green test proves only the code path that the test actually executed.
```

## Day 03 reusable lessons

- Model grid locations as coordinate values.
- Use a set when the answer depends on uniqueness.
- Include the initial state before processing transitions.
- Share the visited collection when multiple actors contribute to one answer.
- Use index parity for simple alternating turns.
- Extract pure state-transition helpers.
- Define how unexpected symbols should behave.

# Cross-puzzle patterns

## Pattern 1: Sequential state machine

Used by Day 01 and Day 03.

```text
state = initial state

for each instruction:
    state = transition(state, instruction)
```

Day 01 state:

```text
current floor
```

Day 03 state:

```text
current coordinate plus visited coordinates
```

## Pattern 2: Parse, transform, aggregate

Used by Day 02.

```text
raw input
    -> parsed domain values
    -> per-value calculation
    -> accumulated total
```

This pattern appears frequently in Advent of Code.

## Pattern 3: Shared parser, different calculation

Part One and Part Two often consume the same input representation.

Avoid parsing the same format through two unrelated code paths unless the parts genuinely require different models.

## Pattern 4: Early exit

Used by Day 01 Part Two.

When the puzzle asks for the first matching position, stop as soon as the condition is satisfied.

Do not calculate the rest of the sequence when it cannot change the answer.

## Pattern 5: Uniqueness tracking

Used by Day 03.

If the question contains phrases such as:

- unique values;
- distinct locations;
- already visited;
- seen before;

consider `HashSet<T>`.

# Data-structure selection guide

| Required operation | Likely structure |
| --- | --- |
| Running total or current state | Local scalar variable |
| First matching element | Loop with early return |
| Unique values or fast membership | `HashSet<T>` |
| Lookup by unique key | `Dictionary<TKey,TValue>` |
| Ordered values with duplicates | `List<T>` |
| First-in, first-out processing | `Queue<T>` |
| Last-in, first-out processing | `Stack<T>` |
| Repeated priority selection | `PriorityQueue<TElement,TPriority>` |
| Fixed grid with bounded dimensions | Array or two-dimensional array |
| Sparse or unbounded grid | Dictionary or set of coordinates |
| Small local composite value | Tuple or small record struct |
| Validated domain concept | Named class, record, or record struct |

Choose based on operations, not only on the visual form of the input.

# Correctness reasoning template

For an iterative puzzle algorithm, document:

## Initial state

What is true before processing any input?

Example:

```text
Santa begins at coordinate (0, 0), and that house is already visited.
```

## Transition

How does one input item change the state?

Example:

```text
The direction character changes exactly one coordinate component by one.
```

## Invariant

What remains true after every iteration?

Example:

```text
The visited set contains every house occupied so far.
```

## Termination

Why does the final state answer the question?

Example:

```text
After all directions, the visited set contains exactly all houses that received a visit.
```

This is a lightweight correctness argument and is often more valuable than describing syntax line by line.

# Complexity checklist

For each Part, record:

- input-size variable;
- number of passes over input;
- cost of the main collection operation;
- maximum collection size;
- early-exit behavior;
- parsing allocations;
- any brute-force search range;
- whether Part Two changes complexity.

Avoid writing only `O(n)` without defining what `n` represents.

# Algorithm testing strategy

## Official examples

Official examples verify the central rule and provide trusted expected values.

## Small boundary cases

Useful cases include:

- one instruction;
- returning to the initial state;
- repeated visits;
- odd versus even instruction counts;
- one input line;
- equal dimensions;
- minimal valid domain values.

## Part-specific behavior

Do not assume that Part One examples automatically verify Part Two.

## Validation cases

Verify the selected policy for:

- null;
- empty string;
- whitespace;
- malformed tokens when the parser promises a specific error;
- unsupported symbols when the solver promises to reject them.

## Regression cases

When a bug is found, add the smallest test that would have failed before the fix.

# Common algorithm mistakes

- Solving the story instead of the reduced computational problem.
- Selecting a collection before identifying required operations.
- Forgetting the initial state.
- Mixing one-based positions with zero-based indexes.
- Recomputing a normalized input inside a loop.
- Parsing separately in Part One and Part Two without need.
- Using a list when uniqueness is the core requirement.
- Continuing after the first answer is already known.
- Mutating shared state between puzzle runs.
- Hiding invalid input behavior behind a fallback without documenting it.
- Testing a copied implementation or the wrong Day class.
- Reporting complexity without considering parsing allocations.

# Planned Day 04 algorithm direction

Day 04 introduces a different pattern: brute-force search with cryptographic hashing.

Expected high-level structure:

```text
candidate = first positive integer

loop:
    hash secret key plus candidate

    if hash has required prefix:
        return candidate

    candidate++
```

Key learning topics will include:

- MD5 hashing APIs;
- byte representation versus hexadecimal strings;
- checking leading zero nibbles efficiently;
- extracting one shared search helper for both Parts;
- CPU-bound performance;
- choosing test cases that keep CI fast;
- documenting brute-force complexity honestly.

The implementation should be documented only after its exact algorithm and tests are complete.

# Template for future puzzle notes

Copy this structure when another Day is completed:

```markdown
# Day XX — Puzzle Title

## Problem model

Reduce the story to the computational task.

## Input representation

Explain parsing and the selected domain model.

## Part One

Describe state, transition, and pseudocode.

## Part Two

Explain what changes and what is reused.

## Data structures

Explain required operations and why the structures fit.

## Correctness

Document initial state, invariant, and termination.

## Complexity

Define input variables and record time and space costs.

## Edge cases and validation

Explain assumptions and tested boundaries.

## Common mistakes

Record likely failure modes.

## Reusable lessons

Summarize patterns useful beyond this puzzle.
```

# Related pages

- [[Adding a New Puzzle]] — complete implementation and integration workflow.
- [[C# Deep Dives]] — language concepts used by the algorithms.
- [[Testing Strategy]] — test design and project conventions.
- [[Design Decisions]] — architectural decisions surrounding puzzle execution.
- [2015 puzzle guides](https://github.com/lkdrm/Advent_of_Code_Lab/tree/main/docs/2015) — full per-Day documentation.
