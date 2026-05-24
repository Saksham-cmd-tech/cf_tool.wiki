# Commands

This page documents all available `cfmate` CLI commands and their usage.

## Overview

`cfmate` provides the following commands:

- `cf get` — fetch and display a problem
- `cf get <contest_id>` — browse a contest interactively
- `cf run` — run a solution against sample tests
- `cf create` — create contest folders and solution files
- `cf explore` — browse all problems with fuzzy search
- `cf update -p` — refresh the global problem list
- `cf cache` — manage cached problems
- `cf doctor` — run environment diagnostics

### Quick command reference

| Command                | Description                            |
| ---------------------- | -------------------------------------- |
| `cf get 1829A`         | Fetch and display a problem            |
| `cf get 1829`          | Browse a contest interactively         |
| `cf run 1829A.cpp`     | Run solution against sample tests      |
| `cf run A.py -p 1829A` | Run with explicit problem ID           |
| `cf create 1829A py`   | Create contest folder + solution file  |
| `cf explore`           | Browse all problems with fuzzy search  |
| `cf explore -e dp`     | Open explorer pre-filtered by tag/name |
| `cf update -p`         | Refresh global problem list            |
| `cf cache list`        | Show cached problems                   |
| `cf cache update`      | Refresh local folder cache             |
| `cf cache clear`       | Clear cached problems                  |
| `cf doctor --fix`      | Diagnose and auto-fix issues           |

## `cf get`

Fetch and display a Codeforces problem.

### Usage

```bash
cf get <problem_id>
```

Browse a contest interactively:

```bash
cf get <contest_id>
```

When browsing a contest, select a problem in the TUI and press Enter to fetch it.

### Examples

```bash
cf get 1829A
cf get 1829
cf get 1829D --no-cache
```

### Options

- `--no-cache`
  Skip cache and fetch the problem again from Codeforces.

### Behavior

- If the problem is cached → loads instantly
- If not cached → fetches from Codeforces and stores locally
- When browsing a contest, shows solved progress and allows interactive selection
- Displays:
  - problem title
  - statement
  - input/output format
  - sample test cases

## `cf run`

Run a solution file against sample test cases.

### Usage

```bash
cf run <file> [options]
```

### Examples

```bash
cf run solution.py --problem 1829A
cf run 1829A.py
cf run A.py -p 1829A
cf run 1829D.cpp
```

### Options

- `--problem`, `-p`
  Specify problem ID manually
- `--time-limit <ms>`
  Override execution time limit (milliseconds)

### Behavior

- Determines problem ID:
  - from `--problem`, or
  - inferred from filename (e.g. `1829A.py`)
- Loads problem from cache (or fetches if missing)
- Runs all sample test cases
- Compares output with expected output
- Displays:
  - pass/fail status
  - differences (if failed)
- Marks the problem solved after all tests pass, using the normalized `problem.id`

### Exit Codes

- `0` → all tests passed
- `1` → one or more tests failed

## `cf create`

Create contest folders and/or solution files.

### Usage

```bash
cf create <target> [lang]
```

### Modes

#### 1. Create contest folder

```bash
cf create 1829
```

Creates:

```text
contest1829/
```

#### 2. Create file inside current contest folder

```bash
cf create A py
```

Requirements:

- Must be inside a `contest<id>/` directory

Creates:

```text
1829A.py
```

#### 3. Create folder + file

```bash
cf create 1829A py
```

Creates:

```text
contest1829/
  1829A.py
```

### Language Argument

Supported values:

```text
py, cpp, c, java, js, ts, rb, go, rs
```

Aliases are supported:

```text
python → py
c++    → cpp
javascript → js
```

### Behavior

- Creates folder if it does not exist
- Generates file using language template
- Saves preferred language after first use
- Optionally fetches and caches the problem

## `cf explore`

Browse all Codeforces problems with fuzzy search.

### Usage

```bash
cf explore
cf explore -e dp
```

### Behavior

- Loads the global problem list from `~/.cfmate/problems_cache.json`
- Supports pre-filtering by tag or name with `-e`
- Displays solved problems with a green `✓`
- Keeps solved state across refreshes
- Allows selecting a problem and pressing Enter to fetch it

### Solved progress

`cf explore` uses solved progress stored in `~/.cfmate/solved.json`.
IDs are normalized with `strip().upper()` so solved state is consistent across casing and file references.

## `cf update -p`

Refresh the global Codeforces problem list.

### Usage

```bash
cf update -p
```

### Notes

- Refreshes `~/.cfmate/problems_cache.json`
- Used by `cf explore` and contest browsing metadata

## `cf cache`

Manage cached problems.

### Usage

```bash
cf cache <command>
```

### `cf cache list`

List all cached problem IDs.

```bash
cf cache list
```

### `cf cache update`

Refresh locally cached problems in the current working folder.

```bash
cf cache update
```

### `cf cache clear <problem_id>`

Remove a specific problem from cache.

```bash
cf cache clear 1829A
```

### `cf cache clear`

Remove all cached problems.

```bash
cf cache clear
```

## `cf doctor`

Diagnose environment issues and dependencies.

### Usage

```bash
cf doctor
cf doctor --fix
```

### Behavior

- Runs spinner-based checks one by one
- Displays `✓`, `⚠`, or `✗` for each check
- Summarizes fail and warning counts at the end
- `--fix` attempts automated repairs where possible

### Example

A typical diagnostic run may show:

- `Checking Python... ✓`
- `Checking Playwright... ⚠`
- `Checking browser setup... ✗`

## Command Behavior Summary

| Command                       | Description                       |
| ----------------------------- | --------------------------------- |
| `cf get <problem_id>`         | Fetch and display problem         |
| `cf get <contest_id>`         | Browse contest interactively      |
| `cf run <file>`               | Run solution against sample tests |
| `cf create <target> [lang]`   | Create folders and solution files |
| `cf explore`                  | Browse problems with fuzzy search |
| `cf update -p`                | Refresh the global problem list   |
| `cf cache list`               | Show cached problems              |
| `cf cache clear <problem_id>` | Clear one problem from cache      |
| `cf cache clear`              | Clear all cached problems         |
| `cf doctor`                   | Run environment diagnostics       |

## Gotchas

- `cf get 1829` opens a contest browser, not a direct problem fetch
- `cf explore -e dp` pre-filters the explorer by tag or name
- `cf update -p` refreshes the global metadata cache in `~/.cfmate/problems_cache.json`
- `cf cache update` refreshes the local folder cache in the current working directory
- `cf run A.py -p 1829A` records solved status for `1829A`, not `A`

## Notes

- Commands operate relative to the current working directory
- Cache is stored locally in `.cf_cache/`
- Global problem metadata lives in `~/.cfmate/problems_cache.json`
- Solved progress is tracked in `~/.cfmate/solved.json`
- `cf explore` and contest browsing display solved progress consistently
- Some commands may require internet access for first use
