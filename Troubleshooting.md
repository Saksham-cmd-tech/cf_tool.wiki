# Troubleshooting

This page lists common issues and their solutions when using `cfmate`.

---

## Problem: Cloudflare / "Just a moment..." error

### Symptoms

* `cf get` fails to fetch problem
* You see messages like:
  * `Access denied (403)`
  * `Could not locate problem statement`
  * Page shows "Just a moment..."

### Cause

* Codeforces is protected by Cloudflare
* Playwright browser is not installed

### Solution

Run:

```bash
playwright install chromium
```

---

## Problem: Command not found

### Error

```text
cf: command not found
```

### Cause

* `cfmate` is not installed
* Python `bin/` or `Scripts/` directory is not in `PATH`

### Solution

Reinstall:

```bash id="lq2t1y"
pip install cfmate
```

Ensure your Python environment is active and restart the terminal.

---

## Problem: Incorrect version being used

### Symptoms

* Changes are not reflected
* Old behavior persists

### Cause

* Using a globally installed version instead of local development version

### Solution

Reinstall in editable mode:

```bash id="kq6v8u"
pip install -e .
```

---

## Problem: Could not fetch problem

### Message

```text
↳ Could not fetch problem (offline?). File created anyway.
```

### Possible Causes

* No internet connection
* Codeforces request blocked (Cloudflare)
* Problem does not exist
* Parsing error

### Solution

* Check internet connection
* Retry command
* Verify problem ID

---

## Problem: Cache not created in expected location

### Symptoms

* `.cf_cache/` appears in wrong directory

### Cause

* Command executed from a different working directory
* Cache created relative to current directory

### Solution

* Ensure you are in the correct directory before running commands
* For `cf create`, cache is stored inside the contest folder

---

## Problem: Tests always fail

### Symptoms

* Output does not match expected output

### Cause

* Extra spaces or newlines
* Incorrect formatting
* Logic error in solution

### Solution

* Compare output carefully
* Check for trailing spaces or newline issues
* Print debug output locally

---

## Problem: Compiler or runtime not found

### Examples

```text
g++: command not found
node: command not found
```

### Cause

* Required language runtime is not installed

### Solution

Install the required tools:

* Python → install Python 3
* C++ → install `g++`
* Java → install JDK
* Node.js → install Node

---

## Problem: Time limit exceeded locally

### Symptoms

* Program runs too slowly during `cf run`

### Cause

* Inefficient algorithm
* Large input size

### Solution

* Optimize algorithm
* Use fast I/O where applicable

---

## Problem: Permission denied

### Error

```text
Permission denied
```

### Cause

* Restricted system permissions

### Solution

Install using:

```bash id="v2kz0x"
pip install --user cfmate
```

---

## Notes

* Cache files can be safely deleted at any time
* Most issues are related to environment setup or input/output formatting

---

## Related Pages

* [[Home]]
* [[Commands]]
* [[Cache System]]
