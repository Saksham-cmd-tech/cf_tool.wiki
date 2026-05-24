# Cache System

This page describes how caching works in `cfmate`.

## Overview

`cfmate` stores fetched problems locally to avoid repeated network requests.

Cached problems are reused automatically across commands such as:

- `cf get`
- `cf run`
- `cf create`
- `cf explore`

Additionally, `cfmate` maintains a global problem dataset and solved progress records for fast searching and progress tracking.

## Cache Location

Cache is stored in a `.cf_cache/` directory.

### Default behavior

When running commands like:

```bash
cf get 1829A
cf run 1829A.py
```

Cache is created in the current working directory:

```text
.cf_cache/
  ├── 1829A.json
  ├── 1829D.json
```

### With `cf create`

When using:

```bash
cf create 1829A py
```

Cache is stored inside the contest folder:

```text
contest1829/
  ├── 1829A.py
  └── .cf_cache/
      └── 1829A.json
```

### Global Cache

A global problem dataset is stored at:

```text
~/.cfmate/problems_cache.json
```

This cache is used by `cf explore` and contest browsing for fast fuzzy search.

### Solved Progress

Solved problem IDs are stored at:

```text
~/.cfmate/solved.json
```

IDs are normalized with `strip().upper()` on both read and write, so solved state is consistent across casing and input formats.

## Cache Format

Each problem is stored as a JSON file:

```json
{
  "id": "1829A",
  "title": "Problem Title",
  "url": "https://codeforces.com/contest/1829/problem/A",
  "statement": "...",
  "input_format": "...",
  "output_format": "...",
  "time_limit": "...",
  "memory_limit": "...",
  "sample_tests": [
    {
      "input": "...",
      "expected_output": "..."
    }
  ]
}
```

## Cache Behavior

| Scenario          | Behavior                       |
| ----------------- | ------------------------------ |
| Not cached        | Fetch from Codeforces and save |
| Cached            | Load from local JSON           |
| Corrupted cache   | Ignore and re-fetch            |
| `--no-cache` used | Skip cache and overwrite       |

## Cache Usage in Commands

### `cf get`

- Uses cache if available
- Fetches and stores if not

### `cf run`

- Loads problem from cache
- Fetches automatically if missing

### `cf create`

- Optionally fetches problem into cache
- Stores cache inside contest folder

### `cf explore`

- Uses global problem cache (`~/.cfmate`)
- Loads solved state during `load()` so progress persists across refreshes
- Shows solved problems with a green `✓`
- Does not fetch individual problems until selected

### Contest browsing

- `cf get <contest_id>` opens the contest browser
- Problem list shows solved count like `1/6 solved`
- Enter fetches the selected problem

## Managing Cache

### List cached problems

```bash
cf cache list
```

### Remove a specific problem

```bash
cf cache clear 1829A
```

### Clear all cached problems

```bash
cf cache clear
```

### Refresh global problem list

```bash
cf update -p
```

Refresh the current folder cache:

```bash
cf cache update
```

## Notes

- Cache is local to the directory where commands are run
- Cache improves performance and reduces network usage
- Internet is required only for the first fetch
- Cache files are safe to delete at any time
- Global problem cache is shared across all projects
- Solved progress is shared in `~/.cfmate/solved.json`
- `cf explore` and contest browsing use solved tracking consistently
