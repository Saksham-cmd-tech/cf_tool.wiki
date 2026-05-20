# Architecture

This page describes the internal structure and workflow of `cfmate`.

---

## Overview

`cfmate` is organized into modular components, each responsible for a specific part of the workflow:

* CLI interface
* Problem fetching
* HTML parsing
* Caching
* Solution execution
* Output formatting

---

## Project Structure

```text
cf_tool/
├── cli.py          # Command-line interface (Typer)
├── scraper.py      # HTTP + browser-based fetching (Codeforces pages)
├── parser.py       # Extract problem data from HTML
├── runner.py       # Execute solutions against test cases
├── formatter.py    # Format terminal output (Rich)
├── cache.py        # Local JSON cache system
├── models.py       # Data models (Problem, TestCase)
├── templates.py    # Language templates for file creation
├── utils.py        # Helper functions
```

---

## Core Components

### CLI (`cli.py`)

* Entry point for all commands
* Defines commands using Typer
* Handles argument parsing and routing

---

### Scraper (`scraper.py`)

* Fetches problem HTML from Codeforces

* Uses a hybrid strategy:

  * Fast HTTP requests (`requests`)
  * Browser fallback (`Playwright`) for Cloudflare-protected pages

* Includes:

  * automatic Chromium installation
  * stealth browser configuration
  * user-agent rotation
  * human-like delays

* Returns raw HTML content

---

### Parser (`parser.py`)

* Converts HTML into structured data

* Extracts:

  * title
  * statement
  * input/output format
  * constraints
  * sample test cases

* Produces a `Problem` object

---

### Cache (`cache.py`)

* Stores problems locally as JSON

* Supports:

  * load
  * save
  * clear
  * list

* Cache location:

  * current directory
  * or contest folder (via `cf create`)

---

### Runner (`runner.py`)

* Executes user solutions

* Handles:

  * compilation (if required)
  * execution
  * input/output piping

* Compares output with expected results

---

### Formatter (`formatter.py`)

* Formats terminal output
* Uses Rich for styling
* Displays:

  * problem statements
  * test results
  * diffs

---

### Models (`models.py`)

Defines structured data:

```text
Problem
└── sample_tests: List[TestCase]
```

* Used across parser, cache, and runner

---

### Templates (`templates.py`)

* Provides boilerplate code for supported languages
* Used by `cf create`
* Ensures consistent starting point for solutions

---

## Workflow

### Fetching a Problem

```text
CLI → scraper → parser → cache → formatter
```

1. CLI receives command (`cf get`)
2. Scraper fetches HTML (requests or browser fallback)
3. Parser extracts structured data
4. Cache stores problem locally
5. Formatter displays output

---

### Running a Solution

```text
CLI → cache → runner → formatter
```

1. CLI receives command (`cf run`)
2. Cache loads problem
3. Runner executes solution with sample inputs
4. Output is compared with expected results
5. Formatter displays pass/fail

---

### Creating Files

```text
CLI → templates → file system → cache (optional)
```

1. CLI parses target (contest/problem)
2. Template is selected based on language
3. File and folder are created
4. Problem may be fetched and cached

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

* Each module is independent and reusable
* Cache acts as the central data source after first fetch
* Commands interact through shared data models
* Network access is only required for initial problem fetch
* Browser fallback is used only when HTTP requests are blocked

---

## Related Pages

* [[Home]]
* [[Commands]]
* [[Cache System]]
* [[Troubleshooting]]