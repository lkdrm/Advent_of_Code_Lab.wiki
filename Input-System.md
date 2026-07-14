# Input System

Advent of Code Lab separates puzzle algorithms from physical input storage.

Puzzle implementations receive input as a string. They do not open files,
construct paths, or distinguish between demo and personal files.

## Responsibility overview

```mermaid
flowchart TD
    SOURCE["Source demo input"]
    BUILD[".NET build"]
    RUNTIME["Runtime Inputs directory"]
    RESOLVER["InputsRootPathResolver"]
    PROVIDER["FilePuzzleInputProvider"]
    PUZZLE["IPuzzle"]

    SOURCE --> BUILD
    BUILD --> RUNTIME
    RUNTIME --> RESOLVER
    RESOLVER --> PROVIDER
    PROVIDER --> PUZZLE
```

The current implementation uses the local file system, but application code
depends on `IPuzzleInputProvider`, not directly on `File`.

## Input abstraction

The application requests input through:

```csharp
public interface IPuzzleInputProvider
{
    Task<string> GetInputAsync(
        PuzzleId id,
        PuzzleInputKind inputKind,
        CancellationToken cancellationToken);
}
```

The contract contains:

- the requested year and day;
- the selected input kind;
- a cancellation token.

It does not expose a physical file path.

This allows another implementation to load input from a database, HTTP service,
embedded resource, or browser-local file without changing puzzle algorithms.

## Input kinds

Two input kinds are supported:

```csharp
public enum PuzzleInputKind
{
    Demo,
    Personal
}
```

| Input kind | Purpose | Git policy |
| --- | --- | --- |
| `Demo` | Safe example input for development and verification | Committed |
| `Personal` | User-specific Advent of Code input | Never committed |

The application service validates the enum before asking the provider to load
input.

## File naming convention

Input paths follow this structure:

```text
Inputs/{kind}/{year}/day{day:00}.txt
```

Examples:

```text
Inputs/demo/2015/day01.txt
Inputs/demo/2015/day03.txt
Inputs/local/2015/day01.txt
Inputs/local/2015/day03.txt
```

Days always use two digits:

```text
day01.txt
day02.txt
day03.txt
...
day25.txt
```

This provides predictable sorting and path generation.

## Source and runtime locations

Demo files are stored in the source project under:

```text
src/Aoc.Abstractions/Inputs/demo/2015/
```

The project file marks them for copying:

```xml
<None Update="Inputs\demo\2015\day03.txt">
  <CopyToOutputDirectory>Always</CopyToOutputDirectory>
</None>
```

After building the CLI, the runtime copy appears under:

```text
src/Aoc.Cli/bin/Debug/net10.0/Inputs/demo/2015/day03.txt
```

or for a Release build:

```text
src/Aoc.Cli/bin/Release/net10.0/Inputs/demo/2015/day03.txt
```

The application reads runtime files rather than assuming that the repository
source directory is available.

## Why `AppContext.BaseDirectory` is used

The process working directory is not stable.

A user can start the application from:

- the repository root;
- `src/Aoc.Cli`;
- Visual Studio;
- the compiled output directory;
- another PowerShell location.

Therefore, this is unreliable:

```csharp
Directory.GetCurrentDirectory()
```

The CLI starts resolution from:

```csharp
AppContext.BaseDirectory
```

`AppContext.BaseDirectory` points to the directory containing the running
application.

For example:

```text
D:\Games\Codding\Advent_of_Code_Lab\
  src\Aoc.Cli\bin\Debug\net10.0\
```

This makes path resolution independent of the command's starting directory.

## Root-path resolution

`InputsRootPathResolver` searches upward through the directory hierarchy:

```csharp
DirectoryInfo? currentDirectory =
    new(Path.GetFullPath(startPath));

while (currentDirectory != null)
{
    var candidate = Path.Combine(
        currentDirectory.FullName,
        "Inputs");

    if (Directory.Exists(candidate))
    {
        return candidate;
    }

    currentDirectory = currentDirectory.Parent;
}
```

The search ends when:

- an `Inputs` directory is found; or
- the file-system root is reached.

If no directory is found, the resolver throws:

```csharp
DirectoryNotFoundException
```

## Runtime registration

The resolved path is supplied to the input provider during application startup:

```csharp
var inputsRootPath =
    InputsRootPathResolver.Resolve(AppContext.BaseDirectory);

services.AddSingleton<IPuzzleInputProvider>(
    _ => new FilePuzzleInputProvider(inputsRootPath));
```

`FilePuzzleInputProvider` stores the normalized full path:

```csharp
_inputsRootPath = Path.GetFullPath(inputsRootPath);
```

Puzzle execution does not repeat the root-directory search.

## Building the requested path

The provider maps the input kind to a folder:

```csharp
var inputFolderName = inputKind switch
{
    PuzzleInputKind.Demo => "demo",
    PuzzleInputKind.Personal => "local"
};
```

It then combines safe path segments:

```csharp
Path.Combine(
    _inputsRootPath,
    inputFolderName,
    id.Year.ToString(),
    $"day{id.Day:D2}.txt");
```

`Path.Combine` is used instead of manually adding `/` or `\`.

This keeps path construction portable between Windows, Linux, and macOS.

## Asynchronous file reading

The provider reads input using:

```csharp
await File.ReadAllTextAsync(
    inputPath,
    cancellationToken);
```

File reading is asynchronous because it is an I/O operation.

The cancellation token allows Ctrl+C to interrupt input loading without
terminating the process abruptly.

Puzzle solving remains synchronous because the current algorithms are
CPU-bound and complete quickly.

## Missing files

Before reading, the provider checks:

```csharp
if (!File.Exists(inputPath))
{
    throw new FileNotFoundException(...);
}
```

The exception contains:

- the full expected path;
- a message explaining how to resolve the problem;
- the missing filename.

`PuzzleExecutionService` logs the failed execution.

`MainConsoleMenu` converts the exception into a user-friendly message:

```text
Input file was not found.
```

The CLI remains running and can offer another puzzle execution.

## Other file-system failures

| Failure | Exception | CLI behavior |
| --- | --- | --- |
| File does not exist | `FileNotFoundException` | Shows the expected input location |
| Access denied | `UnauthorizedAccessException` | Explains that the file cannot be accessed |
| Read failure | `IOException` | Explains that the file could not be read |
| Cancellation | `OperationCanceledException` | Exits the menu loop |
| Unexpected error | Other exception | Refers the user to structured logs |

Detailed diagnostic information remains in JSON logs.

## Personal input policy

Personal Advent of Code input belongs to the individual account that downloaded
it.

Personal files must not be:

- committed to Git;
- added to demo directories;
- included in documentation;
- printed to logs;
- written to Markdown result files;
- attached to Issues or Pull Requests.

The expected runtime structure is:

```text
Inputs/local/{year}/dayXX.txt
```

The repository contains a `.gitignore` rule intended to keep local input files
untracked.

Before committing, always verify:

```powershell
git status --short
```

Personal input content should never appear in the output.

## Demo input policy

Demo input must be safe to publish.

A demo file should:

- come from the public puzzle examples;
- be small and understandable;
- support manual CLI verification;
- have known expected answers;
- be committed with the corresponding Day implementation.

Demo input must not be copied from the user's personal Advent of Code input.

## Adding input for a new day

For Day04, add:

```text
src/Aoc.Abstractions/Inputs/demo/2015/day04.txt
```

Ensure the file is copied into build output:

```xml
<None Update="Inputs\demo\2015\day04.txt">
  <CopyToOutputDirectory>Always</CopyToOutputDirectory>
</None>
```

After building, verify:

```text
src/Aoc.Cli/bin/Debug/net10.0/Inputs/demo/2015/day04.txt
```

Then execute Day04 through the CLI with `Demo` input.

## Testing strategy

Infrastructure tests use temporary directories rather than real repository
inputs.

A test can create:

```text
<temporary-root>/demo/2015/day03.txt
```

and provide the temporary root to `FilePuzzleInputProvider`.

Tests verify:

- correct demo path construction;
- correct personal path construction;
- asynchronous content reading;
- missing-file behavior;
- cancellation;
- root-path discovery;
- operation from different starting directories.

Temporary files are removed after the test.

## Current design benefits

- puzzle classes never access the file system;
- application logic depends on an interface;
- paths are constructed consistently;
- the CLI works from different working directories;
- file reading supports cancellation;
- personal input remains separate from demo input;
- infrastructure behavior can be tested with temporary directories.

## Potential improvement

Demo input copy rules are currently listed individually in the project file.

A future refactoring could replace per-day entries with a wildcard convention,
for example copying every demo `.txt` file under `Inputs/demo`.

That improvement should be covered by build and runtime verification before the
manual entries are removed.

## Related pages

- [Architecture Overview](Architecture-Overview)
- [Execution Flow](Execution-Flow)
- [Structured Logging](Structured-Logging)
- [Testing Strategy](Testing-Strategy)
- [Adding a New Puzzle](Adding-a-New-Puzzle)