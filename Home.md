# 🎄 Advent of Code Lab Wiki

Welcome to the knowledge base for
[Advent of Code Lab](https://github.com/lkdrm/Advent_of_Code_Lab).

Advent of Code Lab is a modern .NET learning platform for solving, running,
testing, and documenting Advent of Code puzzles.

The project focuses not only on correct puzzle answers, but also on clean C#,
application architecture, dependency injection, automated testing, structured
logging, documentation, and continuous integration.

## Project status

| Area | Status |
| --- | --- |
| Platform | .NET 10 |
| Advent of Code 2015 | 5 / 25 days completed |
| Completed puzzles | Day 01, Day 02, Day 03, Day 04, Day 05 |
| Automated tests | 132 |
| Interactive CLI | Ready |
| Structured logging | Ready |
| Automatic puzzle discovery | Ready |
| GitHub Actions CI | Ready |
| Markdown result export | Ready |
| Current focus | Advent of Code 2015 — Day 06 |

## Wiki contents

### Getting started

- [Getting Started](Getting-Started)
- [Adding a New Puzzle](Adding-a-New-Puzzle)
- [Development Workflow](Development-Workflow)

### Architecture

- [Architecture Overview](Architecture-Overview)
- [Execution Flow](Execution-Flow)
- [Dependency Injection and Puzzle Discovery](Dependency-Injection-and-Puzzle-Discovery)
- [Input System](Input-System)
- [Structured Logging](Structured-Logging)

### Quality

- [Testing Strategy](Testing-Strategy)
- [CI and Pull Request Automation](CI-and-Pull-Request-Automation)
- [Design Decisions](Design-Decisions)
- [Troubleshooting](Troubleshooting)

### Learning

- [C# Deep Dives](CSharp-Deep-Dives)
- [Puzzle Algorithm Notes](Puzzle-Algorithm-Notes)

## Documentation boundaries

The repository documentation and Wiki have different responsibilities:

- `README.md` presents the project and provides a quick start.
- `CONTRIBUTING.md` defines development and pull-request rules.
- `docs/2015` contains versioned guides for individual puzzle days.
- This Wiki explains architecture, development decisions, workflows, and
  reusable C# concepts in greater depth.

Puzzle-specific guides remain in the main repository so that they are reviewed
and versioned together with the corresponding code.

## Core principles

- Keep puzzle algorithms independent from infrastructure.
- Use shared abstractions for puzzle execution.
- Keep personal puzzle inputs private.
- Register puzzles through conventions instead of manual startup changes.
- Write descriptive unit tests without underscores in test names.
- Add XML documentation to every puzzle implementation and test.
- Merge changes only through pull requests with green CI.
- Preserve both the implementation and the reasoning behind it.

## Repository links

- [Repository](https://github.com/lkdrm/Advent_of_Code_Lab)
- [README](https://github.com/lkdrm/Advent_of_Code_Lab/blob/main/README.md)
- [Contributing rules](https://github.com/lkdrm/Advent_of_Code_Lab/blob/main/CONTRIBUTING.md)
- [Advent of Code 2015 guides](https://github.com/lkdrm/Advent_of_Code_Lab/tree/main/docs/2015)
- [GitHub Actions](https://github.com/lkdrm/Advent_of_Code_Lab/actions)