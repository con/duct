# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.
Follow @CONTRIBUTING.rst too, including its "AI-assisted contributions" section on attributing your work.

## Pull requests
- Open pull requests only as drafts (`gh pr create --draft`).
- Never mark a pull request ready for review; the human responsible for it does that.
- Write the description from @.github/pull_request_template.md, keeping its sections; `gh pr create --body` does not apply the template for you.
  Leave the "I have read, understood, and run all of this change" box unticked: the human ticks it.

## Build & Test Commands
- A virtual environment should be used (see .local.CLAUDE.md or ~/.claude/CLAUDE.md if they exist for venv locations)
- Install: `python -m pip install -e .[all]`
- Run all tests: `tox`
- Run specific test file: `tox -- -s -v test/test_file.py`
- Run specific test: `tox -e py3 -s -v -o addopts="" test/test_file.py::test_function`
- Lint: `tox -e lint`
- Type check: `tox -e typing`

## Development and Project Structure
- this project has one main entry point: 'con-duct' with subcommands
  - 'duct' is a convenience alias to 'con-duct run'
  - `run`: executes commands (no external dependencies)
  - `ls`, `plot`, `pprint`: work with duct logs (may have external dependencies)
- CLI argument parsing lives in @src/con_duct/cli.py
- Main execution logic lives in @src/con_duct/duct_main.py
- Each con-duct command has a separate file (ls.py, plot.py, pprint_json.py)


- All tests are under `test/` folder
- `pytest` package is used for testing
- Project by default uses only standard Python libraries
  - if additional library is needed, should go under "all" of `options.extras_require` within `setup.cfg`
- @CONTRIBUTING.rst might provide more information about releasing etc

## Code Style Guidelines
- use pre-commit to fix style
- Types: Use strict typing with annotations; `from __future__ import annotations`
- Naming: Classes (PascalCase), functions/variables (snake_case), constants (UPPER_SNAKE_CASE)
- Error handling: Use explicit try/except with informative messages; log exceptions
- prefer `Pathlib` over `os.path`
- Documentation: Use indented docstrings with complete parameter descriptions

When making changes, follow existing patterns in surrounding code.
