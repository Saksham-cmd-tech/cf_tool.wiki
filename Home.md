# cfmate

`cfmate` is a command-line tool for working with Codeforces problems directly from the terminal.

It provides commands to fetch problem statements, run solutions against sample tests, and manage local caching, allowing a streamlined competitive programming workflow.

---

## Overview

`cfmate` supports the following core operations:

* Fetch and display Codeforces problems
* Run solutions against sample test cases
* Create contest folders and solution files
* Explore problems interactively
* Cache problems locally for faster access

---

## Quick Start

```bash
pip install cfmate
```

Fetch a problem:

```bash
cf get 1829A
```

Run a solution:

```bash
cf run 1829A.py
```

Create a solution file:

```bash
cf create 1829A py
```

Explore problems:

```bash
cf explore
```

---

## Commands

### `cf get`

Fetch and display a problem.

```bash
cf get <problem_id>
```

Open a contest browser:

```bash
cf get <contest_id>
```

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
cf create 2227
cf create A py
cf create 2227A py
```

---

### `cf explore` (NEW)

Explore all Codeforces problems interactively.

```bash
cf explore
cf explore -e dp
```

* Supports fuzzy search by name, tag, or rating
* Navigate using keyboard and press Enter to fetch

---

### `cf update` (NEW)

Update global problem dataset.

```bash
cf update -p
```

---

### `cf cache`

Manage cached problems.

```bash
cf cache list
cf cache clear <problem_id>
cf cache clear
```

---

## Cache

Problems are stored locally in a `.cf_cache/` directory.

* When using `cf get` or `cf run`, cache is created in the current directory
* When using `cf create`, cache is stored inside the contest folder

Global problem list is stored at:

```bash
~/.cfmate/problems_cache.json
```

---

## Supported Languages

* Python
* C++
* C
* Java
* JavaScript
* TypeScript
* Go
* Rust
* Ruby

---

## Notes

* Problem data is fetched from Codeforces and cached locally
* Network access is required for the first fetch
* Cached problems are reused automatically

---

## Related Pages

* [[Installation]]
* [[Commands]]
* [[Cache System]]
* [[Troubleshooting]]
* [[Architecture]]
