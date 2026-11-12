# FAQ

### Why not just compare the two average scores?
With a small benchmark, averages move a lot by chance. At 100 questions and about 70% accuracy, each model's score has a standard error of roughly 4.6 points, so a 2-point gap is often noise. OpenBench pairs the models question by question, which removes much of that noise, and reports a confidence interval and a test.

### Which test does OpenBench use?
- **Binary metrics** (right or wrong per question): an exact McNemar test.
- **Continuous scores, or comparisons involving repeated runs:** a paired sign-flip permutation test. It is exact for up to 20 non-zero differences and Monte Carlo above that.

p-values are adjusted with Holm (or Benjamini–Hochberg) within clearly defined families. See the [statistical methodology](https://github.com/lakshaychhaba0001-sys/openbench-ai/blob/main/docs/statistical_methodology.md).

### The result is "not significant". Are the models equivalent?
No. Not finding a difference is different from showing there is none. To claim equivalence, pass a margin you chose in advance with `--equivalence-margin`. OpenBench then runs an exact TOST for binary metrics. For continuous metrics, equivalence is reported descriptively only, because the method didn't pass its calibration study.

### How many questions do I need?
It depends on how small a difference matters to you. As a rough guide, telling apart models that differ by a few points usually takes hundreds of questions, not dozens. The built-in datasets have 20 questions per category: good for trying the tool, too small for real decisions. A sample-size planner is on the [roadmap](https://github.com/lakshaychhaba0001-sys/openbench-ai/blob/main/ROADMAP.md).

### Why run a model more than once?
Many models give different answers to the same question on different runs. Repeated runs (`--repetitions N`) measure that, and comparisons use the per-question average across repetitions. Repetitions never reuse each other's cached answers.

### Does a seed make results reproducible?
Seeds are recorded and passed to providers that support them (Ollama), but providers may still vary, especially on GPUs or hosted APIs. OpenBench's own analysis *is* deterministic: the same inputs and seed give identical output on Python 3.10–3.13.

### Which models can I use?
Built in:
- **Ollama:** local models.
- **Hugging Face transformers:** experimental.
- **Local Python callables.**
- **A mock provider** for testing.

An adapter for OpenAI-compatible servers (vLLM, LM Studio, llama.cpp and hosted APIs) is [issue #8](https://github.com/lakshaychhaba0001-sys/openbench-ai/issues/8).

### Does OpenBench send my data anywhere?
No. Analysis, preference and audit commands never call a provider or the network. Only `openbench run` contacts the provider you configure.

### Can I use my own dataset?
Yes. Any JSONL file whose records have `id`, `category`, `prompt` and `expected_answer` (plus optional `metadata`) works. Run `openbench validate-dataset <file> --quality-checks` first.

### Where do I ask something that isn't here?
In [Discussions → Q&A](https://github.com/lakshaychhaba0001-sys/openbench-ai/discussions).
