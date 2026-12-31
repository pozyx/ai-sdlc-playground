# AI SDLC playground

A deliberately simple to-do app, built with Claude Code step by step, from the issue to the merged pull request. **It isn't a real product:** the process is the point.
It is where the [AI SDLC plugin](https://github.com/pozyx/ai-sdlc-plugin) grew, and where it is tried out.

**Want to use the process in your own project?** Go to the [plugin](https://github.com/pozyx/ai-sdlc-plugin): its README says what it does and how to install it.

**Want the story behind it?** Read [From Idea to Merge: A Practical SDLC with Claude Code and GitHub](https://martinpozor.substack.com/p/from-idea-to-merge). It follows one feature of this app, the CSV export, through every stage.

## See the process at work

Every regular piece of work has a folder in [`docs/work/`](docs/work/), with one file for each stage. Small changes have only their pull request. A good one to start with is [the due dates](docs/work/3-due-dates/):

| File | What it holds |
|---|---|
| [`intent.md`](docs/work/3-due-dates/intent.md) | The problem, who has it, and what is left out |
| [`spec.md`](docs/work/3-due-dates/spec.md) | How it should behave, with criteria that a test can check |
| [`plan.md`](docs/work/3-due-dates/plan.md) | The design choices, the steps and the tests |
| [`verify.md`](docs/work/3-due-dates/verify.md) | What was checked, and how |
| [`review.md`](docs/work/3-due-dates/review.md) | What the review found, and the approval for the merge |

The process changed on the way, so older items look a little different from newer ones. How it improved itself is in [`docs/retros/`](docs/retros/).

## The app

- [User guide](docs/user-guide.md): how to use it.
- [Features](docs/features.md): what it does now, rule by rule, with the issues that shaped it.

Both are kept up to date by the process itself: a change that alters behaviour updates them on its own branch.

## Run it

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet run --project src/TodoApp
```

Open the URL it prints. Tasks are stored in a local SQLite file (`src/TodoApp/todos.db`).

## Test it

```bash
dotnet test
```

## Layout

| Path | What |
|---|---|
| `src/TodoApp` | The app: a Blazor Web App (server interactivity) with EF Core and SQLite |
| `tests/TodoApp.Tests` | xUnit tests of the service, and bUnit tests that render the page, all with an in-memory SQLite database |
| `docs/work/` | One folder for each regular piece of work |
| `docs/features.md`, `docs/user-guide.md` | What the app does now, and how to use it |
| `docs/retros/`, `docs/process-log.md` | How the process was improved, and open ideas for it |
| `docs/plugin-trial.md` | How the plugin was tried out before 1.0, and what was found |
| `docs/SDLC-PRACTICE-PLAN.md`, `docs/journal/`, `docs/guide/` | The plan and the notes of the course that this repo began as |
| `evals/code-reviewer/` | A test of the plugin's reviewer: does it find planted mistakes? |
| `.claude/` | This repo's half of the process: its profile `sdlc.json`, the settings and the project's own rules |
| `.github/workflows/` | Build and tests, the review by Claude, `@claude` on issues, and the maintenance check |

## Work on it with the plugin

The settings here already switch the plugin on, but don't install it. Do that once per clone:

```bash
claude plugin marketplace add pozyx/ai-sdlc-plugin && claude plugin install sdlc@ai-sdlc --scope project
```

## How it began

This repo began as a practice course, in passes: [the plan](docs/SDLC-PRACTICE-PLAN.md). The `v0` tag marks the start. To go through it yourself:

```bash
git switch -c my-run v0
```

> Heads-up: v0 contains **deliberate bugs**, reported as GitHub issues. Finding and fixing them is
> part of the exercise. The answer key is in `docs/.answers/`. Don't peek.
