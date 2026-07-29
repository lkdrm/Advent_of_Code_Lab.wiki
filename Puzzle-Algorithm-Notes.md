# Puzzle Algorithm Notes

This page records the algorithmic reasoning behind completed Advent of Code puzzles in Advent of Code Lab.

It focuses on state, data structures, invariants, complexity, trade-offs, and reusable problem-solving patterns rather than only preserving final code.

## Current puzzle map

| Day | Puzzle | Core algorithm | Main data structure | Time | Extra space |
| ---: | --- | --- | --- | --- | --- |
| 01 | Not Quite Lisp | Sequential state update and early exit | Integer counter | O(n) | O(1) |
| 02 | I Was Told There Would Be No Math | Parse, transform, and aggregate | Immutable dimension value | O(n) | O(n) with current line splitting |
| 03 | Perfectly Spherical Houses in a Vacuum | Grid traversal and uniqueness tracking | `HashSet<(int X, int Y)>` | Average O(n) | O(u) |
| 04 | The Ideal Stocking Stuffer | Increasing brute-force search with MD5 prefix validation | Reusable byte buffers and `Span<byte>` | O(km) | O(m) |

Where:

- `n` is the number of input items processed;
- `u` is the number of unique visited positions;
- `k` is the lowest candidate satisfying the required hash prefix;
- `m` is the byte length of the secret key plus candidate number.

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

# Day 01 вЂ” Not Quite Lisp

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

## Input normalization

Part Two normalizes the input once before the indexed loop:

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

## Day 01 reusable lessons

- Reduce story instructions to numeric state changes.
- Keep only state required by the answer.
- Stop immediately when searching for the first occurrence.
- Distinguish zero-based indexes from one-based positions.
- Do not choose a data structure merely because the input resembles another familiar problem.

# Day 02 вЂ” I Was Told There Would Be No Math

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
L Г— W Г— H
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

# Day 03 вЂ” Perfectly Spherical Houses in a Vacuum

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

## Regression lesson

An earlier version of the Part Two null test accidentally constructed `Day02`
instead of testing the `Day03` instance. The test remained green because both
classes rejected null, but it did not verify the intended implementation.

The corrected test calls:

```csharp
_puzzle.SolvePartTwo(null!)
```

This illustrates an important principle:

```text
A green test proves only the code path that the test actually executed.
```

This regression is now fixed, and the test directly exercises `Day03`.

## Day 03 reusable lessons

- Model grid locations as coordinate values.
- Use a set when the answer depends on uniqueness.
- Include the initial state before processing transitions.
- Share the visited collection when multiple actors contribute to one answer.
- Use index parity for simple alternating turns.
- Extract pure state-transition helpers.
- Define how unexpected symbols should behave.

# Day 04 вЂ” The Ideal Stocking Stuffer

Official puzzle: [Advent of Code 2015 Day 04](https://adventofcode.com/2015/day/4)

## Problem model

The input is a secret key. A positive decimal number is appended to that key,
and the combined value is hashed with MD5.

The computational problem is:

```text
find the lowest positive candidate
whose MD5 hash has the required hexadecimal prefix
```

Example candidate:

```text
abcdef609043
```

The story can therefore be reduced to an increasing search:

```text
candidate = 1

while candidate does not match:
    candidate++

return candidate
```

## Part One and Part Two

The parts share the complete search algorithm.

| Part | Required hexadecimal prefix | Demo answer for `abcdef` |
| --- | --- | ---: |
| Part One | Five zeroes | `609043` |
| Part Two | Six zeroes | `6742839` |

Only the required prefix length changes:

```csharp
Solve(input, requiredLeadingHexZeroes: 5);
Solve(input, requiredLeadingHexZeroes: 6);
```

## Why brute force is appropriate

MD5 is designed so that nearby inputs do not produce predictably related
outputs.

The hashes of:

```text
abcdef1
abcdef2
abcdef3
```

cannot be used to calculate the next matching candidate directly.

The solver must test candidates in order. This is CPU-bound work because the
dominant operation is repeated hashing rather than file or network I/O.

## Search order and early return

Candidates are checked in strictly increasing order:

```text
1, 2, 3, 4, ...
```

The method returns immediately after the first matching hash.

This gives the central correctness guarantee:

```text
Every smaller positive candidate was checked and rejected before the
returned candidate was accepted.
```

Therefore, the returned candidate is the lowest valid number.

## Binary and hexadecimal representation

MD5 produces 128 bits:

```text
128 bits = 16 bytes
```

One byte contains two hexadecimal characters:

```text
8 bits = 2 Г— 4-bit hexadecimal digits
```

Five leading hexadecimal zeroes require:

```text
hash byte 0 = 00000000
hash byte 1 = 00000000
upper half of byte 2 = 0000
```

The byte-level test is:

```csharp
hash[0] == 0
hash[1] == 0
(hash[2] & 0xF0) == 0
```

The mask:

```text
0xF0 = 11110000
```

keeps only the upper four bits of the third byte.

Six leading hexadecimal zeroes require three complete zero bytes:

```csharp
hash[0] == 0
hash[1] == 0
hash[2] == 0
```

## Generalized prefix validation

The implementation supports odd and even prefix lengths:

```csharp
var completeZeroBytes = requiredLeadingHexZeroes / 2;
var requiresHalfByte = requiredLeadingHexZeroes % 2 != 0;
```

For five zeroes:

```text
5 / 2 = 2 complete zero bytes
5 % 2 = 1 additional half byte
```

For six zeroes:

```text
6 / 2 = 3 complete zero bytes
6 % 2 = 0 additional half bytes
```

This keeps Part One and Part Two on the same verified code path.

## Allocation-aware candidate construction

A straightforward implementation might create several objects per candidate:

```csharp
var candidate = $"{secretKey}{number}";
var bytes = Encoding.ASCII.GetBytes(candidate);
var hash = MD5.HashData(bytes);
var hexadecimalHash = Convert.ToHexString(hash);
```

With millions of candidates, this would create millions of temporary strings
and arrays.

The current implementation instead creates one reusable candidate buffer:

```csharp
var candidateBytes =
    new byte[secretKeyBytes.Length + 10];
```

The secret key is copied into the beginning once:

```text
[a][b][c][d][e][f][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
```

Only the decimal candidate area changes:

```text
[a][b][c][d][e][f][1]
[a][b][c][d][e][f][2]
[a][b][c][d][e][f][3]
```

Ten extra bytes are sufficient for the decimal representation of any positive
`Int32`.

## Direct number formatting

`Utf8Formatter.TryFormat` writes the candidate number directly into the
available byte region:

```csharp
Utf8Formatter.TryFormat(
    number,
    numberDestination,
    out var numberByteCount);
```

This avoids:

- `number.ToString()`;
- a temporary number string;
- encoding that string into another byte array.

Decimal digits have the same byte values in ASCII and UTF-8, so the formatted
bytes can be hashed directly.

## Span views

`Span<T>` provides a safe view over contiguous memory without copying it.

The number destination begins immediately after the secret key:

```csharp
var numberDestination = candidateBytes.AsSpan(
    secretKeyBytes.Length);
```

The source passed to MD5 contains only the meaningful bytes:

```csharp
candidateBytes.AsSpan(0, candidateLength)
```

Unused bytes at the end of the reusable array are excluded from the hash.

## Stack-allocated hash buffer

The MD5 output size is fixed, small, and known:

```csharp
Span<byte> hash = stackalloc byte[16];
```

The same sixteen bytes are overwritten on every iteration.

This avoids allocating a new hash array for every candidate and keeps the
short-lived fixed-size buffer outside garbage-collected heap memory.

The variable-size candidate buffer remains a managed array because its size
depends on input length. Keeping user-controlled large values away from
`stackalloc` avoids unnecessary stack-overflow risk.

## Why the algorithm remains synchronous

Hashing is CPU-bound work. Marking the loop `async` would not reduce the number
of required hashes or make one hash cheaper.

The puzzle contract remains synchronous because:

- there is no asynchronous I/O inside the solver;
- the answer depends on sequential lowest-candidate ordering;
- the hot loop benefits more from allocation reduction than async overhead.

The application layer can still coordinate asynchronous input loading and
result writing around the synchronous puzzle algorithm.

## Correctness

The algorithm is correct because:

1. candidate `1` is the first value checked;
2. every next candidate is exactly one greater than the previous candidate;
3. each candidate is encoded as the exact `secretKey + decimal number` value;
4. the byte-level test is equivalent to the required hexadecimal prefix;
5. the method returns only after finding a match;
6. all smaller candidates have already been rejected.

## Complexity

Let:

- `k` be the lowest matching candidate;
- `m` be the byte length of the secret key plus candidate.

Time:

```text
O(km)
```

For the short bounded candidate strings used here, this is commonly described
as approximately:

```text
O(k)
```

Extra space:

```text
O(m)
```

The candidate and hash buffers are reused, so space does not grow with the
number of attempts.

## Match probability

Each hexadecimal digit has sixteen possible values.

Five leading zeroes have approximate probability:

```text
1 / 16^5 = 1 / 1,048,576
```

Six leading zeroes have approximate probability:

```text
1 / 16^6 = 1 / 16,777,216
```

One additional required zero makes a random match approximately sixteen times
less likely. A particular input is not guaranteed to take exactly sixteen
times longer because hash results are unpredictable.

## Validation and tests

The public methods reject:

- `null`;
- empty input;
- whitespace-only input.

Trailing file whitespace is removed before hashing.

The automated tests cover:

- the two official Part One examples;
- a known Part Two result;
- null handling for both Parts;
- empty and whitespace-only handling for both Parts.

The complete test suite currently contains 122 passing tests.

## Day 04 reusable lessons

- Use increasing search and early return when the lowest match is required.
- Check binary data directly when text conversion is unnecessary.
- Use bit masks to validate partial bytes.
- Reuse buffers inside high-iteration loops.
- Use `Span<T>` for non-owning memory views.
- Reserve `stackalloc` for small bounded values.
- Keep CPU-bound algorithms synchronous unless concurrency is deliberately
  introduced.
- Optimize the hot loop before considering parallel execution.
- Share the search helper when puzzle parts differ only by a parameter.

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

## Pattern 6: Increasing brute-force search

Used by Day 04.

```text
candidate = first allowed value

loop:
    evaluate candidate

    if candidate matches:
        return candidate

    candidate++
```

This pattern is appropriate when:

- candidates have a strict ordering;
- the lowest match is required;
- no direct formula identifies the answer;
- evaluating one candidate is deterministic.

The first returned match is minimal because all smaller candidates were
evaluated first.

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
| Repeated transformation in a hot loop | Reusable buffer plus spans |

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
- Converting binary hashes to strings inside a high-iteration loop.
- Allocating new candidate and hash buffers for every brute-force attempt.

# Template for future puzzle notes

Copy this structure when another Day is completed:

```markdown
# Day XX вЂ” Puzzle Title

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

- [[Adding a New Puzzle]] вЂ” complete implementation and integration workflow.
- [[C# Deep Dives]] вЂ” language concepts used by the algorithms.
- [[Testing Strategy]] вЂ” test design and project conventions.
- [[Design Decisions]] вЂ” architectural decisions surrounding puzzle execution.
- [2015 puzzle guides](https://github.com/lkdrm/Advent_of_Code_Lab/tree/main/docs/2015) вЂ” full per-Day documentation.