# Getting Started

This guide explains how to clone, build, test, and run Advent of Code Lab for the first time.

No personal Advent of Code input is required for the initial run. The repository contains demo inputs for the implemented puzzles.

## Prerequisites

| Tool | Requirement | Purpose |
| --- | --- | --- |
| .NET SDK | .NET 10 SDK selected by `global.json` | Build and run the solution |
| Git | A current Git client | Clone the repository and manage branches |
| Terminal | PowerShell, Windows Terminal, Bash, or equivalent | Run .NET and Git commands |
| IDE | Visual Studio, JetBrains Rider, or Visual Studio Code | Optional development environment |

Verify the installed SDK:

```powershell
dotnet --version
dotnet --info
```

The SDK version must satisfy the configuration in `global.json`.

## Clone the repository

```powershell
git clone https://github.com/lkdrm/Advent_of_Code_Lab.git
cd Advent_of_Code_Lab
git switch main
```

Confirm that the working tree is clean:

```powershell
git status --short
```

No output means there are no local changes.

## Restore dependencies

From the repository root:

```powershell
dotnet restore AdventOfCodeLab.slnx
```

Restore downloads the NuGet packages required by the projects in the solution.

## Build the solution

```powershell
dotnet build AdventOfCodeLab.slnx `
    --configuration Release `
    --no-restore
```

A successful build verifies that all production and test projects compile together.

Expected result:

```text
Build succeeded.
```

## Run all tests

```powershell
dotnet test AdventOfCodeLab.slnx `
    --configuration Release `
    --no-build `
    --verbosity normal
```

The repository currently contains four test projects covering:

- shared abstractions and model invariants;
- application execution behavior;
- infrastructure and file-system behavior;
- Advent of Code 2015 puzzle implementations.

All tests must pass before a change can be merged into `main`.

See [[Testing Strategy]] for the complete testing approach.

## Run the CLI

Start the interactive application:

```powershell
dotnet run --project src/Aoc.Cli/Aoc.Cli.csproj
```

The terminal displays the Advent of Code Laboratory menu.

For each execution, select:

1. a puzzle;
2. an input kind;
3. a puzzle part.

The available part options are:

| Option | Behavior |
| --- | --- |
| Part One | Runs only `SolvePartOne` |
| Part Two | Runs only `SolvePartTwo` |
| Both | Runs both parts and reports each result separately |

After execution, the CLI displays a table containing the puzzle part, answer, and execution duration.

## Choose an input kind

Advent of Code Lab separates reusable demo input from private personal input.

| Input kind | Source control | Intended use |
| --- | --- | --- |
| Demo | Committed | Examples, development, and repeatable verification |
| Personal | Ignored | The private input assigned to one Advent of Code account |

### Demo input

Choose `Demo` for the first run.

Demo files for implemented puzzles are copied into the runtime `Inputs` directory during the build.

The runtime structure is:

```text
Inputs/
└── demo/
    └── 2015/
        ├── day01.txt
        ├── day02.txt
        └── day03.txt
```

### Personal input

Personal input files are not included in the repository.

If a personal file is missing, the CLI displays its exact expected path. Create the file at that location using the following naming convention:

```text
Inputs/local/{year}/day{day-number-with-two-digits}.txt
```

Example:

```text
Inputs/local/2015/day03.txt
```

Never commit, publish, log, or paste personal puzzle input into a pull request or Wiki page.

See [[Input System]] for input resolution and privacy rules.

## First successful run

For a simple verification:

1. start the CLI;
2. select `2015/Day 01 - Not Quite Lisp`;
3. select `Demo`;
4. select `Both`;
5. verify that results are displayed for Part One and Part Two;
6. choose whether to run another puzzle.

The same execution passes through the input provider, application service, puzzle implementation, result models, logging pipeline, and CLI renderer.

See [[Execution Flow]] for a detailed sequence diagram.

## Structured logs

Puzzle execution produces structured diagnostic events.

The logging pipeline records:

- execution start;
- completion of each puzzle part;
- cancellation;
- execution failure.

The interactive CLI remains user-friendly, while JSON log files preserve technical details for diagnostics.

See [[Structured Logging]] for event identifiers, file behavior, and log-reading commands.

## Solution structure

| Project | Responsibility |
| --- | --- |
| `Aoc.Abstractions` | Shared contracts, identifiers, metadata, and enums |
| `Aoc.Application` | Puzzle execution orchestration and result models |
| `Aoc.Infrastructure` | File-system input loading and runtime path resolution |
| `Aoc.Year2015` | Advent of Code 2015 puzzle implementations |
| `Aoc.Cli` | Composition root and interactive terminal interface |
| `*.Tests` | Automated verification for each corresponding layer |

Dependencies point toward shared abstractions. Puzzle classes do not open files or configure application services.

See [[Architecture Overview]] for the complete dependency diagram.

## Useful development commands

| Task | Command |
| --- | --- |
| Restore | `dotnet restore AdventOfCodeLab.slnx` |
| Build | `dotnet build AdventOfCodeLab.slnx` |
| Test | `dotnet test AdventOfCodeLab.slnx` |
| Run CLI | `dotnet run --project src/Aoc.Cli/Aoc.Cli.csproj` |
| Check formatting whitespace | `git diff --check` |
| Show changed files | `git status --short` |
| Show current branch | `git branch --show-current` |

## Before starting development

Create a dedicated branch from the latest `main`:

```powershell
git switch main
git pull --ff-only
git switch -c feature/short-description
```

Do not commit directly to `main`.

All changes enter `main` through a pull request with successful required status checks.

See [[Development Workflow]] for the complete branch, commit, and pull-request process.

## Getting-started checklist

- [ ] The repository is cloned.
- [ ] The .NET SDK matches `global.json`.
- [ ] Package restore succeeds.
- [ ] The complete solution builds.
- [ ] All tests pass.
- [ ] The CLI starts.
- [ ] A demo puzzle runs successfully.
- [ ] Personal input remains outside Git.
- [ ] A development branch is used for changes.

## Next steps

- Read [[Architecture Overview]] to understand the project boundaries.
- Read [[Execution Flow]] to follow a puzzle from menu selection to result.
- Read [[Adding a New Puzzle]] before implementing another Advent of Code day.
- Read [[Development Workflow]] before creating a pull request.
- Use [[Troubleshooting]] when a build, test, input, logging, or CI problem occurs.
