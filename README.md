# AutoFixer review agent

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

AutoFixer turns a bounded error-log excerpt into a draft code proposal for
human review. It is a review aid, not an autonomous production deployment
system.

## Features

- Reads a bounded local error-log excerpt
- Generates exact, reviewable `old`/`new` source edits
- Requires one unambiguous match for every proposed edit
- Parses generated Python with `ast` before a branch update
- Supports draft pull-request creation only
- Keeps API credentials out of logs and ignores `.env`

## Quick start

Use Python 3.11 or newer, then run `python -m pip install -r requirements.txt`.
Set `GEMINI_API_KEY` and an explicit approved `GEMINI_MODEL` in a local `.env`.
Set `GITHUB_TOKEN` and `GITHUB_REPO` only when you intend to create a draft PR.
Those values are never printed and `.env` is ignored.

## Usage

Analyze an error log without publishing:

```bash
python main.py --log error.log
```

Create a draft PR after the model returns one to five exact edits:

```bash
python main.py --log error.log --publish
```

Add `--publish` only after configuring the GitHub credentials and reviewing the
target repository policy.

The publisher permits only relative `.py` paths, requires each old fragment to
match exactly once, parses the resulting source with `ast`, and uses GitHub’s
blob SHA when updating the branch. It does not execute generated code, merge
PRs, or clear the input log.

The optional `watcher.py` handles truncation and retries a failed callback, but
it does not implement production backoff, sandboxing or test execution. Run
the target project’s tests and review every draft manually.

## Checks

`python -m pytest -q`, `ruff check .`, `python -m compileall -q .`, and
`python -m pip_audit -r requirements.txt` are the intended local checks.
Generated proposals are unverified until the target project’s test suite is
run by a reviewer.
