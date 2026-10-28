# Agent instructions

## Branches

The default branch is `main`. It already contains `README.md` and `.gitignore`. Do not commit on it. Cut a new branch from the latest `origin/main`, and do the work there.

When the branch is ready, push it and open a pull request into `main`. Use `gh pr create`. The title follows the commit style below. The body is a short description of what changed. Do this without waiting for the user to open it.

One branch has one open pull request. Papers share the `literature` branch, so later paper commits update that pull request. If it has already been merged, open a new pull request from `literature`. For any other work, use a new branch per related change.

If the branch conflicts with `origin/main`, `origin/main` is the base. Rebase onto the latest `origin/main`. Keep `origin/main`'s version of each shared file, then reapply only this branch's commits.

## Commits

Commit each related change on its own, as soon as that change is done. Use a brief subject line that starts with `fix`, `update`, or `feat`.

- `feat` for a new addition
- `update` for a change to existing work
- `fix` for a correction

Stage only the files that belong to that change. Leave unrelated edits for their own commit.

One paper in `literature/` is one commit. Adding two papers means two commits. Each commit includes only that paper's list entry and its note.

Examples:

- `feat: add DeepLog to literature`
- `update: revise DeepLog evaluation notes`
- `fix: correct DeepLog venue year`



## Python

Code in this repository is Python. Use `uv` with the virtual environment at `.venv` and Python 3.14.

`pyproject.toml` is the project file. Keep `requires-python` at `>=3.14`. Create the environment with `uv venv --python 3.14 .venv`. Do not commit `.venv`.