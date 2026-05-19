# Installation

This page describes how to install and set up `cfmate`.

---

## Requirements

* Python **3.11 or higher**
* Internet connection (required for fetching problems)

---

## Install from PyPI

Install the latest version using `pip`:

```bash
pip install cfmate
```

---

## Verify Installation

After installation, verify that the CLI is available:

```bash
cf --help
```

If installed correctly, this will display the list of available commands.

---

## Upgrade

To update to the latest version:

```bash
pip install --upgrade cfmate
```

---

## Uninstall

To remove `cfmate`:

```bash
pip uninstall cfmate
```

---

## Development Installation (Editable Mode)

If you are working on the project locally:

```bash
git clone https://github.com/Saksham-cmd-tech/cf_tool.git
cd cf_tool
pip install -e .
```

This installs the tool in editable mode, so local changes are reflected immediately.

---

## Virtual Environment (Recommended)

It is recommended to install `cfmate` inside a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate      # Linux / macOS
.venv\Scripts\activate         # Windows

pip install cfmate
```

---

## Troubleshooting

### Command not found

If `cf` is not recognized:

* Ensure Python’s `Scripts` / `bin` directory is in your `PATH`
* Restart your terminal after installation

---

### Incorrect version being used

If changes are not reflected:

* Ensure you are using the correct Python environment
* If using editable install, reinstall with:

```bash
pip install -e .
```

---

### Permission issues

If installation fails due to permissions:

```bash
pip install --user cfmate
```

---

## Next Steps

* [[Home]]
* [[Commands]]
* [[Cache System]]
