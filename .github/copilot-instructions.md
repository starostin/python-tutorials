# Python Tutorials Project - AI Agent Instructions

## Project Overview
This is a Python tutorials repository focused on educational Python code examples. The codebase contains self-contained Python scripts demonstrating programming concepts, including data modeling with Pydantic and basic function definitions.

## Code Patterns
- **Pydantic Data Models**: Use `BaseModel` for structured data with automatic validation and type conversion, as seen in `test.py`:
  ```python
  from pydantic import BaseModel

  class User(BaseModel):
      id: int
      name: str = "John Doe"
      signup_ts: datetime | None = None
      friends: list[int] = []

  user = User(**external_data)
  print(user)
  ```
- **Direct Execution and Output**: Scripts run standalone with `python filename.py`, printing results directly to console without completion messages.

## Development Workflow
- **Execution**: Run Python files directly with `python filename.py` in the terminal.
- **Environment**: Use the virtual environment in `myenv/` (Python 3.14) with dependencies listed in `requirements.txt` (Flask stack) and additional packages like Pydantic installed in the environment.
- **No Build Process**: Pure Python scripts without compilation or complex dependencies.

## File Organization
- Place tutorial scripts in the root directory with descriptive names (e.g., `test.py` for Pydantic examples, `test2.py` for function definitions).
- Keep examples minimal and focused on single concepts.

## Coding Standards
- Use Python 3 syntax exclusively.
- Import from standard library (`datetime`) and third-party packages (`pydantic`).
- Prefer class-based models for data structures with type hints.
- Include example data parsing and printing for demonstration.