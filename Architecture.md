# Architecture

This page describes the internal structure and workflow of `cfmate`.

---

## Overview

`cfmate` is organized into modular components, each responsible for a specific part of the workflow:

- CLI interface
- Problem fetching
- HTML parsing
- Caching
- Solution execution
- Output formatting
- Core logic layer
- Interactive exploration
- Solved-progress tracking
- Environment diagnostics

---

## Project Structure

```text
cf_tool/
├── cli.py              # Command-line interface (Typer)
├── core.py             # Core logic layer (problem resolution)
├── scraper.py          # HTTP + browser-based fetching (Codeforces pages)
├── parser.py           # Extract problem data from HTML
├── runner.py           # Execute solutions against test cases
├── formatter.py        # Format terminal output (Rich)
├── cache.py            # Local JSON cache system
├── cache_problems.py   # Global problem list cache (~/.cfmate)
├── explore.py          # Interactive problem explorer
├── question.py         # Contest problem browser
├── progress.py         # Solved-problem tracking (~/.cfmate/solved.json)
├── doctor.py           # Environment diagnostics and auto-fix
├── models.py           # Data models (Problem, TestCase)
├── templates.py        # Language templates for file creation
├── utils.py            # Helper functions
```

---

## Core Components

### CLI (`cli.py`)

- Entry point for all commands
- Defines commands using Typer
- Handles argument parsing and routing
- Delegates problem logic to `core.py`

---

### Core (`core.py`)

- Centralized problem resolution logic
- Handles:
  - cache lookup
  - fetching
  - parsing
  - saving
  - problem ID normalization
- Used by:
  - `cf get`
  - `cf run`
  - `cf explore`
  - contest browser

---

### Scraper (`scraper.py`)

- Fetches problem HTML from Codeforces
- Uses a hybrid strategy:
  - fast HTTP requests (`requests`)
  - browser fallback (`Playwright`) for Cloudflare-protected pages
- Includes:
  - automatic Chromium installation
  - stealth browser configuration
  - user-agent rotation
  - human-like delays
- Returns raw HTML content

---

### Parser (`parser.py`)

- Converts HTML into structured data
- Extracts:
  - title
  - statement
  - input/output format
  - constraints
  - sample test cases
- Produces a `Problem` object

---

### Cache (`cache.py`)

- Stores problems locally as JSON
- Supports:
  - load
  - save
  - clear
  - list
- Cache location:
  - current directory
  - or contest folder (via `cf create`)

---

### Global Cache (`cache_problems.py`)

- Stores Codeforces problem metadata for fast search
- Used by `cf explore`
- Location:

```text
~/.cfmate/problems_cache.json
```

---

### Progress Tracking (`progress.py`)

- Tracks solved problems in:

```text
~/.cfmate/solved.json
```

- Normalizes all IDs with `strip().upper()` on both read and write
- Ensures casing never causes solved-state mismatches
- Used by `runner.py`, `explore.py`, and `question.py`

---

### Runner (`runner.py`)

- Executes user solutions
- Handles:
  - compilation (if required)
  - execution
  - input/output piping
- Compares output with expected results
- On success, calls `mark_solved(problem_id)` using the normalized `problem.id`

---

### Formatter (`formatter.py`)

- Formats terminal output
- Uses Rich for styling
- Displays:
  - problem statements
  - test results
  - diffs

---

### Explorer (`explore.py`)

- Interactive fuzzy search over all problems
- Uses global cache for instant filtering
- Loads solved state during `load()` so it persists through refreshes
- Displays a green `✓` next to solved problems
- Supports pre-filtered search using `-e` by tag or name

---

### Contest Browser (`question.py`)

- Interactive UI for contest problems
- Triggered via `cf get <contest_id>`
- Loads solved progress during `load()` with `strip().upper()` normalization
- Shows contest header like `1/6 solved`
- Allows selecting problems and pressing Enter to fetch them

---

### Diagnostics (`doctor.py`)

- Runs environment checks one by one
- Uses `console.status()` to display spinner-based progress
- Each check resolves to `✓`, `⚠`, or `✗`
- Summarizes fail and warning counts at the end
- Supports `--fix` for automated remediation

---

### Models (`models.py`)

Defines structured data:

```text
Problem
└── sample_tests: List[TestCase]
```

- Used across parser, cache, runner, explorer, and browser

---

### Templates (`templates.py`)

- Provides boilerplate code for supported languages
- Used by `cf create`
- Ensures consistent starting point for solutions

---

## Workflow

### Fetching a Problem

```text
CLI → core → scraper → parser → cache → formatter
```

1. CLI receives command (`cf get`)
2. Core handles resolution logic
3. Scraper fetches HTML (requests or browser fallback)
4. Parser extracts structured data
5. Cache stores problem locally
6. Formatter displays output

---

### Running a Solution

```text
CLI → core → cache → runner → formatter
```

1. CLI receives command (`cf run`)
2. Core resolves problem
3. Cache loads problem
4. Runner executes solution with sample inputs
5. Output is compared with expected results
6. Formatter displays pass/fail

---

### Exploring Problems

```text
CLI → global cache → explorer → core → formatter
```

1. CLI starts explorer (`cf explore`)
2. Global cache is loaded
3. Solved state is applied during load
4. User searches and selects a problem
5. Core resolves selected problem
6. Formatter displays output

---

### Contest Browsing

```text
CLI → global cache → question → core → formatter
```

1. CLI receives command (`cf get <contest_id>`)
2. Contest browser loads problem list and solved counts
3. User selects a problem in the TUI
4. Core resolves selected problem
5. Formatter displays output

---

### Refreshing the Problem List

```text
CLI → cache_problems → ~/.cfmate/problems_cache.json
```

1. CLI receives `cf update -p`
2. Global cache refreshes from the Codeforces API
3. Explorer and browser use updated metadata

---

### Diagnosing the Environment

```text
CLI → doctor → status checks → summary
```

1. CLI receives `cf doctor`
2. Doctor runs checks with spinners
3. Results are displayed as success/warn/fail
4. Summary shows counts and next steps

---

## Data Flow

```text
Codeforces → scraper → parser → Problem → cache (.json)
                                             ↓
                                          runner
                                             ↓
                                         formatter
```

---

## Notes

- Each module is independent and reusable
- Cache acts as the central data source after first fetch
- Global cache enables fast exploration (NEW)
- Commands interact through shared data models
- Network access is only required for initial problem fetch
- Browser fallback is used only when HTTP requests are blocked

---

## Related Pages

- [[Home]]
- [[Commands]]
- [[Cache System]]
- [[Troubleshooting]]
