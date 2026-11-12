# Getting Started

This walks through a full comparison with the built-in **mock** provider, so it needs no API keys and no network. Swap in a real model at the end.

## 1. Install

```bash
git clone https://github.com/lakshaychhaba0001-sys/openbench-ai.git
cd openbench-ai
python -m pip install -e .
```

`pip install openbench-ai` installs the library and the `openbench` command. Clone the repository as well if you want the 10 built-in datasets and the examples.

## 2. Check the data first

```bash
openbench list-datasets
openbench validate-dataset datasets/ --quality-checks
```

The quality audit is read-only. On the built-in data it reports 0 errors, 6 warnings and 8 informational notes, all of them documented.

## 3. Run two models

```bash
openbench run --dataset datasets/reasoning/sample.jsonl --provider mock --model model-a --repetitions 3 --seed 7
openbench run --dataset datasets/reasoning/sample.jsonl --provider mock --model model-b --seed 7
openbench runs list
```

The first command creates a **repeat group** (`grp_...`) of three runs. Each run uses its own seed (7, 8, 9) and records full lineage. The second command creates a single run (`run_...`).

## 4. Compare them

```bash
openbench analyze --runs grp_<group-id> run_<model-b-run> --baseline run_<model-b-run> \
  --format markdown --output comparison.md
```

The report gives, for each metric:
- the mean difference with a confidence interval;
- the test used and its adjusted p-value;
- an effect size;
- wins, losses and ties;
- breakdowns by category and difficulty.

[[Glossary]] explains each term.

## 5. Look at variability

```bash
openbench analyze --runs grp_<group-id> --format markdown --output variability.md
```

This separates noise within a question (answers changing between runs) from spread between questions.

## 6. Use a real model

With [Ollama](https://ollama.com) running locally:

```bash
openbench run --dataset datasets/reasoning/sample.jsonl --provider ollama --model llama3.2 --repetitions 3 --seed 7
```

`configs/local_ollama.yaml` is a ready-made profile: `openbench run --config configs/local_ollama.yaml`.

## Next

- Try `python examples/v040_workflow.py demo`, which also runs blinded preferences and audits.
- Read [[FAQ]] for common questions.
