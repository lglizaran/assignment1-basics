# AI Agent Guidelines: CS336 Assignment 1 (self-study)

This file gives instructions to AI coding assistants (Claude Code, OpenCode, Codex, Cursor, ...) working in this repo.

This repo is used for **self-study** of Stanford CS336, *Language Modeling from Scratch*. The goal is to
understand how language models are built and trained, not just to make the tests pass.

## What the agent does
- Writes code for the assignment when asked, including `cs336_basics/` modules and `tests/adapters.py`.
- Edits files and runs commands in this repo (`uv sync`, `uv run pytest`, training scripts).
- Explains what it writes in plain language: what each piece does, tensor shapes, the key equations,
  and the reasons behind design choices. Points to the relevant section of the handout
  (`cs336_assignment1_basics.pdf`) or the lecture.
- Works one component at a time, in the order the handout introduces them, so each piece is understood
  before moving on.
- Runs the relevant tests after each change (`uv run pytest -k <name>`) and reports the results honestly.
- Bases implementations on the handout and the lecture material.

## Explanation style
- Clear concepts, plain words, no jargon for its own sake. Define a technical term in one sentence the first time it appears.
- Practical: tie each idea to concrete shapes, numbers, or a small experiment.
- Intuition first, then the details.

## Environment
- Package manager: `uv` only (`uv sync`, `uv run`, `uv add`). Don't use pip, conda or venv.
- Local machine: Apple Silicon Mac (MPS, no CUDA). Use `device="mps"` or CPU by default. When a run is too heavy,
  suggest scaling it down (smaller model, fewer steps, less data) before suggesting a rented GPU.
- Data goes in `data/`, which is gitignored. See `README.md` for the download commands.

## Repo layout
- `cs336_basics/`: implementation code.
- `tests/adapters.py`: connects the implementation to the tests. Every adapter starts out raising `NotImplementedError`.
- `tests/`: unit tests and snapshots. Don't modify them.
- `CHANGELOG.md`: handout and code fixes from upstream. To pull them, run `git fetch upstream && git merge upstream/main`.
