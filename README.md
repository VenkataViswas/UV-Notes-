# UV Command Notes

This README contains notes for commonly used **uv** commands with **correct syntax** and usage.

---

## 1. Project Initialization

### Command

```
uv init
```

### Description

* Initializes a new Python project
* Creates `pyproject.toml`
* Stores project metadata and dependency configuration

### When to use

* At the beginning of a new Python project
* Similar to `poetry init` or `npm init`

---

## 2. Create Virtual Environment

### Command

```
uv venv
```

### Description

* Creates a virtual environment (usually `.venv` directory)
* Fast and modern alternative to manually creating venv

### When to use

* After `uv init`
* Before installing dependencies

---

## 3. Activate Virtual Environment

NOTE: There is **no command** called `uv start venv`

### Windows (PowerShell)

```
.venv\Scripts\Activate.ps1
```

### Windows (CMD)

```
.venv\Scripts\activate
```

### macOS / Linux

```
source .venv/bin/activate
```

### Purpose

* Activates the virtual environment
* Ensures packages are installed locally to the project

---

## 4. Add Dependencies

### Command

```
uv add package_name
```

### Example

```
uv add numpy pandas fastapi
```

### Description

* Installs Python packages
* Automatically updates:

  * `pyproject.toml`
  * `uv.lock`

### Advantages

* Faster than pip
* Dependency versions are locked for reproducible builds

---

## 5. Install Dependencies from requirements.txt

### Incorrect Command

```
uv add -r requirement.txt
```

### Correct Command

```
uv add -r requirements.txt
```

### Description

* Installs all dependencies from `requirements.txt`
* Converts them into uv-compatible format

### Use Case

* Migrating an existing pip-based project to uv

---

## 6. Run Python Application

### Incorrect Command

```
uv run pyton main.pu
```

### Correct Command

```
uv run python main.py
```

### Description

* Runs the script inside uv-managed environment
* No need to manually activate the virtual environment

### Best Practice

* Prefer `uv run` over `python main.py`

---

## Recommended UV Workflow

### New Project

```
uv init
uv venv
uv add fastapi numpy pandas
uv run python main.py
```

### Existing Project with requirements.txt

```
uv init
uv venv
uv add -r requirements.txt
uv run python main.py
```

---

## Invalid Commands Summary

| Command              | Issue                      |
| -------------------- | -------------------------- |
| uv start venv        | Invalid command            |
| uv run pyton main.pu | Typo error                 |
| requirement.txt      | Should be requirements.txt |

---

## Key Takeaways

* `uv init`  : Project initialization
* `uv venv`  : Virtual environment creation
* `uv add`   : Dependency management
* `uv run`   : Safe execution inside environment

---

Happy coding with **uv** 🚀
