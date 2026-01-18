# Taskaty

Taskaty is a lightweight, installable **command-line task manager** written in Python. It provides a clean CLI interface for managing personal tasks with persistent local storage, leveraging `argparse` for command parsing and `tabulate` for structured terminal output.

The project is intentionally minimal, focusing on clarity, correctness, and a practical CLI-oriented design rather than external services or databases.

---

## Features

* Fully installable Python CLI tool (`taskaty` command)
* Add tasks with title, description, start date, and optional due date
* Persistent storage using a local text file
* List unfinished tasks or all tasks
* Mark tasks as completed
* Remove individual tasks or reset all tasks
* Clean tabular output in the terminal
* Zero external dependencies beyond `tabulate`

---

## Installation

### Option 1: Local installation

```bash
pip install .
```

This will install the `taskaty` command globally (or inside your virtual environment).

### Option 2: Editable mode (for development)

```bash
pip install -e .
```

---

## Usage

Once installed, use the `taskaty` command from your terminal.

### Add a task

```bash
taskaty add "Write documentation" -d "Prepare README file" -e 2026-01-25
```

Arguments:

* `title` (required)
* `-d / --description` (optional)
* `-s / --start_date` (optional, defaults to today)
* `-e / --end_date` (optional)

---

### List tasks

List unfinished tasks only:

```bash
taskaty list
```

List all tasks (including completed ones):

```bash
taskaty list --all
```

---

### Mark a task as completed

```bash
taskaty check -t 2
```

Marks task number 2 as completed.

---

### Remove a task

```bash
taskaty remove -t 3
```

If no task number is provided, the last task is removed by default.

---

### Reset all tasks

```bash
taskaty reset
```

Removes all stored tasks after confirmation.

---

## Project Structure

```text
taskaty/
│
├── app.py              # CLI entry point and argument parsing
├── Task.py             # Task data model
├── TaskController.py   # Core task management logic
├── __init__.py         # Package entry point
│
├── tasks.txt           # Local task storage file
├── setup.py            # Package configuration
└── taskaty.egg-info/   # Package metadata
```

---

## Data Storage

Tasks are stored locally in a plain text file (`tasks.txt`) using a simple comma-separated format. Each task includes:

* Title
* Description
* Start date
* End date (optional)
* Completion status

This approach keeps the project simple, transparent, and dependency-free.

---

## Dependencies

* Python 3.x
* `tabulate`

---

## Design Notes

* The project follows a clear separation of concerns:

  * **Model** (`Task`)
  * **Controller** (`TaskController`)
  * **CLI Interface** (`app.py`)
* Designed as a practical CLI utility rather than a framework
* Suitable as a learning project or a base for further extension (e.g., file formats, databases, sync)

---

## Author

**Hamza Waleed**

**Full-Stack Developer**

---

## License

This project is provided as-is for educational and personal use.
