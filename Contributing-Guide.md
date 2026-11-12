# Contributing Guide

Thanks for helping! This page is the practical how-to; the rules are in [CONTRIBUTING.md](https://github.com/lakshaychhaba0001-sys/openbench-ai/blob/main/CONTRIBUTING.md).

## Pick something to work on

- **New here?** Look at [good first issues](https://github.com/lakshaychhaba0001-sys/openbench-ai/labels/good%20first%20issue): small tasks with pointers to the code.
- **Want something bigger?** See [help wanted](https://github.com/lakshaychhaba0001-sys/openbench-ai/labels/help%20wanted) and the [v0.5.0 roadmap](https://github.com/lakshaychhaba0001-sys/openbench-ai/blob/main/ROADMAP.md). For larger features, comment with a short plan first, so we can agree on the design.
- **Not sure?** Ask in [Discussions](https://github.com/lakshaychhaba0001-sys/openbench-ai/discussions/26).

Comment on the issue to claim it, so two people don't do the same work.

## Set up

```bash
git clone https://github.com/<your-username>/openbench-ai.git   # your fork
cd openbench-ai
python -m pip install -e ".[dev,config,metrics]"
```

## Check your change

```bash
ruff check src tests examples scripts
pytest -q
python scripts/validate_datasets.py      # if you touched datasets/
```

Optional statistical reference tests:

```bash
python -m pip install -e ".[stats-ref]"
OPENBENCH_RUN_SLOW=1 pytest -q tests/reference
```

## Ground rules

- **Core has no runtime dependencies.** Anything that needs a library goes in an optional extra.
- **Don't change existing datasets or scores.** New data goes in new files.
- **New statistics need evidence:** reference tests against SciPy or statsmodels, and a note in the methodology doc.
- **Never commit secrets.** API keys come from environment variables only.
- **Add tests** for bug fixes and new behaviour.

## Open a pull request

1. Push to a branch on your fork and open a PR against `main`, referencing the issue (`Fixes #13`).
2. CI runs lint and the full test suite on Python 3.10–3.13. First-time contributors' CI starts once a maintainer approves it.
3. You'll get a review, usually within a day or two. Contributors are credited in the release notes.
