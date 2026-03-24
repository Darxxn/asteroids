# Asteroids

A classic Asteroids game built with Python and Pygame.

## Requirements

- [uv](https://docs.astral.sh/uv/getting-started/installation/) — Python package and project manager
- Python 3.13 (managed automatically by uv)

## Setup

1. Clone the repository:

   ```bash
   git clone <repo-url>
   cd asteroids
   ```

2. Create the virtual environment with Python 3.13 pinned to this project:

   ```bash
   uv venv
   ```

   uv will read the `.python-version` file and automatically use Python 3.13 for the environment.

3. Install dependencies:

   ```bash
   uv sync
   ```

## Running the Game

```bash
uv run main.py
```

This runs the game inside the project's virtual environment without needing to activate it manually.
