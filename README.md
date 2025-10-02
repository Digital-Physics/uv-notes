Some notes on using the uv library for virtual environment managent in Python.

# initalize a uv project
uv init

# add some dependencies (for example, the flask library and requests library)
# (this will trigger a .venv virtual environment creation and activate it for adding packages automatically)
# (this will also update pyproject.toml and uv.lock)
uv add flask requests

# get tree of dependencies (very nice)
uv tree

# look at filees and directories created, including hidden ones
ls -la

# activate the .venv for running scripts
source .venv/bin/activate

(then run python3 main.py)

# deactivate environment
deactivate

# running (without activating the virtual environment first... uv will use the one defined)
uv run main.py

# create venv to match the uv.lock file
uv sync

# remove a dependency (which updates toml and lock files)
uv remove flask

# Migrating an old project that uses requirements.txt 
uv pip install -r requirements.txt

# Installing a dependency temporarily for testing purposes (not needed really) (won't update)
uv pip install <package>

# Install and Run Global Tools (like pipx)
uv tool install ruff

# Don't permanently install but temporarily downloads dependency, runs it, then cleans up temp environment
# (this checks my code with the ruff linter without permanently installing)
uv tool run ruff check
# or
uvx ruff check

# see global tools installed
uv tool list

# update all tools
uv tool upgrade --all

