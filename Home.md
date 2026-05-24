# cfmate

`cfmate` is a command-line tool for working with Codeforces problems directly from the terminal.

It provides commands to fetch problem statements, run solutions against sample tests, manage local caching, explore problems interactively, refresh metadata, and diagnose your environment.

---

## Overview

`cfmate` supports the following core operations:

- Fetch and display Codeforces problems
- Browse contests in a terminal UI
- Run solutions against sample test cases
- Create contest folders and solution files
- Explore problems with fuzzy search and solved tracking
- Refresh the global Codeforces problem list
- Diagnose environment issues

---

## Quick Start

```bash
pip install cfmate
```

Fetch a problem:

```bash
cf get 1829A
```

Browse a contest interactively:

```bash
cf get 1829
```

Run a solution:

```bash
cf run 1829A.py
```

Run with explicit problem ID:

```bash
cf run A.py -p 1829A
```

Create a solution file:

```bash
cf create 1829A py
```

Explore problems:

```bash
cf explore
```

Explore by tag or name:

```bash
cf explore -e dp
```

Refresh the global problem list:

```bash
cf update -p
```

Refresh local cache in the current folder:

```bash
cf cache update
```

Check your environment:

```bash
cf doctor
```

> Tip: `cf update -p` refreshes the global metadata file at `~/.cfmate/problems_cache.json`, while `cf cache update` refreshes the current folder cache. Solved progress is tracked in `~/.cfmate/solved.json` and uses normalized IDs to avoid casing mismatches.

---

## Commands

### `cf get`

Fetch and display a problem.

```bash
cf get <problem_id>
```

Browse a contest in a terminal UI:

```bash
cf get <contest_id>
```

Press Enter to fetch the selected problem.

---

### `cf run`

Run a solution against sample test cases.

```bash
cf run <file>
cf run <file> --problem <problem_id>
```

---

### `cf create`

Create contest folders and solution files.

```bash
cf create <target> [lang]
```

Examples:

```bash
cf create 1829
cf create A py
cf create 1829A py
```

---

### `cf explore` (NEW)

Explore all Codeforces problems interactively.

```bash
cf explore
cf explore -e dp
```

- Supports fuzzy search by name, tag, or rating
- Shows solved problems with a green `✓`
- Navigate using keyboard and press Enter to fetch

---

### `cf update -p` (NEW)

Refresh the global problem list from the Codeforces API.

```bash
cf update -p
```

- Replaces the old `cf cache update` command
- Updates `~/.cfmate/problems_cache.json`

---

### `cf cache`

Manage cached problems.

```bash
cf cache list
cf cache clear <problem_id>
cf cache clear
```

---

### `cf doctor` (NEW)

Diagnose environment issues and missing dependencies.

```bash
cf doctor
cf doctor --fix
```

- Runs individual spinner checks
- Shows summary counts for failures and warnings
- `--fix` attempts automated repair where possible

---

## Cache

Problems are stored locally in a `.cf_cache/` directory.

- When using `cf get` or `cf run`, cache is created in the current directory.
- When using `cf create`, cache is stored inside the contest folder.

Global problem list is stored at:

```bash
~/.cfmate/problems_cache.json
```

Solved progress is tracked in:

```bash
~/.cfmate/solved.json
```

---

## Supported Languages

- Python
- C++
- C
- Java
- JavaScript
- TypeScript
- Go
- Rust
- Ruby

---

## Notes

- Problem data is fetched from Codeforces and cached locally
- Network access is required for the first fetch
- Cached problems are reused automatically
- `cf explore` and contest browsing show solved status reliably

---

## Related Pages

- [[Installation]]
- [[Commands]]
- [[Cache System]]
- [[Troubleshooting]]
- [[Architecture]]
