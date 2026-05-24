# Workflows

This page documents common `cfmate` workflows — step-by-step sequences users typically follow to accomplish tasks. Each workflow includes the goal, commands, and helpful notes.

---

## 1. Setup and first run

Goal: install `cfmate` prerequisites, verify the environment, and fetch initial metadata.

Steps:

1. Install requirements (Python, pip, browser for TUI features if needed).

```bash
python -m pip install -r requirements.txt
```

2. Run the doctor to verify environment:

```bash
cf doctor
cf doctor --fix   # try automated fixes
```

3. Download the global problem metadata cache (optional, speeds up `cf explore`):

```bash
cf update -p
```

Notes:

- If the doctor reports Playwright/browser issues, follow the printed instructions to install or configure the browser.
- `cf update -p` writes `~/.cfmate/problems_cache.json`.

---

## 2. Start solving: fetch a problem and run samples

Goal: fetch a problem into the current folder and run sample tests locally.

Steps:

1. Create or navigate to a contest folder (optional):

```bash
cf create 1829A py
cd contest1829
```

2. Fetch a problem (direct fetch):

```bash
cf get 1829A
```

Or browse a contest interactively and fetch from the TUI:

```bash
cf get 1829
```

3. Implement your solution in a language file (e.g., `1829A.py`).

4. Run the solution against sample tests:

```bash
cf run 1829A.py
# or
cf run solution.py --problem 1829A
```

5. When all samples pass, `cf run` will mark the problem solved in `~/.cfmate/solved.json`.

Notes:

- Use `--no-cache` with `cf get` to force re-fetching from Codeforces.
- Filenames like `1829A.py` help `cf run` infer the problem ID automatically.

---

## 3. Create contest scaffolding and files

Goal: set up contest folders and starter files quickly.

Workflows and examples:

### 🧠 1. Create contest folder

Command:

```bash
cf create 1829
```

Creates:

```text
contest1829/
```

✔ no files
✔ just structure

---

### 🧠 2. Create single problem (inside contest)

Command:

```bash
cf create 1829A py
```

Creates:

```text
contest1829/
	└── 1829A.py
```

✔ detects contest
✔ creates folder + file

---

### 🧠 3. Create problem (inside existing contest folder)

Commands:

```bash
cd contest1829
cf create A py
```

Creates:

```text
contest1829/
	├── 1829A.py
```

✔ auto-detects contest ID
✔ cleaner workflow

Notes:

- Supported languages: `py, cpp, c, java, js, ts, rb, go, rs`.
- The tool remembers a preferred language after the first use.

---

## 4. Use the explorer to find problems and track progress

Goal: find problems by tag/name and view solved progress.

Steps:

1. Open the explorer:

```bash
cf explore
```

2. Pre-filter by tag or name:

```bash
cf explore -e dp
```

3. In the explorer TUI, solved problems are marked with a green ✓. Select a problem and press Enter to fetch it.

Notes:

- Explorer uses `~/.cfmate/problems_cache.json` for metadata and `~/.cfmate/solved.json` for solved state.
- To refresh global metadata, run `cf update -p`.

---

## 5. Refresh caches (global vs local)

Goal: ensure you have the latest problem metadata and local caches.

Global metadata (used by `cf explore` and contest browsing):

```bash
cf update -p
# updates ~/.cfmate/problems_cache.json
```

Local cache (refresh problems stored in the current working folder `.cf_cache/`):

```bash
cf cache update
# updates problems cached in the current directory
```

Notes:

- Use `cf cache list` to inspect cached problems in the current folder.
- `cf cache clear <problem_id>` removes one cached problem; `cf cache clear` clears all local cached problems.

---

## 6. Diagnose and fix environment issues

Goal: run automated checks and attempt fixes.

Steps:

1. Run the diagnostic:

```bash
cf doctor
```

2. Attempt automated fixes if available:

```bash
cf doctor --fix
```

Notes:

- The doctor prints a short summary with counts of passed, warned, and failed checks.
- For complex failures (e.g., system permissions), follow the printed remediation steps.

---

## 7. Collaboration / sharing solved progress

Goal: keep solved progress portable between machines or share it with teammates.

Steps:

1. Solved progress is stored at `~/.cfmate/solved.json`. To share or back it up, copy that file:

```bash
cp ~/.cfmate/solved.json ~/Dropbox/solved-backup.json
```

2. To migrate solved progress to another machine, copy the file into `~/.cfmate/solved.json` on the new host.

Notes:

- IDs are normalized with `strip().upper()` so different casing or whitespace won't create duplicate entries.

---

## 8. Example full workflow: from install to solved

1. Install deps.
2. Run `cf doctor --fix`.
3. `cf update -p` to prime the explorer.
4. `cf explore -e dp` to find a practice problem.
5. `cf get 1829A` to fetch the statement.
6. Implement solution in `1829A.py`.
7. `cf run 1829A.py` to run sample tests and mark solved.

---

## When to create additional docs

Create a dedicated page when a topic grows large or needs many examples, for example:

- `Workflows.md` is for concise step-by-step usage; if you expand into many real-world examples, consider `Examples.md`.
- Add `FAQ.md` or `Troubleshooting-Advanced.md` for recurrent user questions or complex debugging steps.

---

If you'd like, I can also:

- Add a short illustrated example per workflow (screenshots or TUI flows).
- Convert these workflows into a single printable cheat-sheet.
