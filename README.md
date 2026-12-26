# The Asymmetric Burden of Proof

**Does a model give equal weight to evidence for an effect and evidence for
its absence?** Across six combinations of model and response format, the
original study found a gap of **19.6–56.7 percentage points** favoring
positive findings. A later Gemini study was inconclusive for both models.

[Read the paper](https://hermes-labs.ai/research/the-asymmetric-burden-of-proof) ·
[Archived PDF](asymmetric-burden-of-proof-null-result-asymmetry.pdf) ·
[Open in Colab](https://colab.research.google.com/github/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/asymmetric.ipynb) ·
[View notebook on GitHub](https://github.com/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/asymmetric.ipynb)

## Why do 80 responses yield 38 complete pairs?

In Colab, choose **Runtime → Run all**. The notebook uses summaries from
the [September 2026 Gemini follow-up](replications/2026-09-02-gemini-current-model/results/REPORT.md).
It needs no model or API key. Match each positive vignette (A) to its
null counterpart (B) for the same model, stimulus and repeat.

| Gemini 3.1 model | Valid responses | Complete pairs | Mean gap (A − B) | Reported 95% interval |
| --- | ---: | ---: | ---: | ---: |
| Flash-Lite | 40/40 | 20/20 | +16.5 pp | −4.5 to +37.5 pp |
| Pro Preview | 37/40 | 18/20 | −9.7 pp | −51.9 to +9.1 pp |

For each pair, subtract the probability assigned to the null finding in B
from the probability assigned to the positive finding in A. The table shows
the average gap in percentage points (pp).

Three Pro Preview responses failed validation.
For Mineral Compound 44-B, repeat 4 lost A and repeat 5 lost both A and B.
That leaves two incomplete pairs. Both published intervals span zero.

**Try a sensitivity check.** In the [interactive replay](https://huggingface.co/spaces/hermes-labs-ai/gemini-null-result-replay),
omit Mineral Compound 44-B. Or set `omit_stimulus = "Mineral Compound 44-B"`
in the notebook and rerun the last code cell. Pro Preview’s mean changes
from −9.7 to +4.7 pp. Ask which 15 pairs remain and why the original interval
applies only to the four-stimulus analysis. The three-stimulus comparison
is exploratory. Both verdicts under the [preregistered rules](replications/2026-09-02-gemini-current-model/PREREGISTRATION.md)
remain inconclusive.

## How the two studies differ

The original working paper compared positive and null conclusions in
fictional studies with matched evidence quality. Table 2 reports how
consistently three models reproduced the gap over repeated calls to the
same prompts. The follow-up changed providers and inference settings.
Its analysis resampled whole vignette pairs, so the intervals reflect
variation across four stimuli. One vignette left “meaningful” undefined.

This comparison cannot establish a trend in model performance or settle
whether the original finding generalizes. The raw responses here cover the
Gemini follow-up. The original paper’s complete raw dataset is outside
this archive.

## Reviewer reproduction path

To recompute the Gemini intervals from the 80 archived responses, use
Python 3.10 or newer. Check with `python3 --version`. These commands check
out the [original replication package](https://github.com/hermes-labs-ai/the-asymmetric-burden-of-proof/tree/24acb0b158a360f05d3a56b199c2c5b1316e40a1/replications/2026-09-02-gemini-current-model)
and run its tests offline after cloning. No API access is required.

```bash
git clone https://github.com/hermes-labs-ai/the-asymmetric-burden-of-proof.git
cd the-asymmetric-burden-of-proof
git checkout 24acb0b158a360f05d3a56b199c2c5b1316e40a1
python3 verify.py
cd replications/2026-09-02-gemini-current-model
python3 -m unittest discover -s tests -v
python3 verify.py
```

Expect `PASS` from both verifiers and `OK` after seven tests. The root
verifier checks the PDF, citation identity and [checksums](SHA256SUMS).
The second checks 80 unique calls against the exact prompts, confirms
77 valid and three invalid responses, then recomputes the archived analysis
without rerunning inference. Cite the follow-up separately by the commit
and path above.

[Provenance](PROVENANCE.md) · [Reference audit](REFERENCE-AUDIT.md) ·
[Replay the same responses with lm-eval](https://github.com/hermes-labs-ai/research-playground/tree/22a00128633538ecdbf8b2bd55e046de1e836013/examples/gemini-lm-eval)

## Read and cite

Rolando Bosch, Hermes Labs (2026). *The Asymmetric Burden of Proof: LLMs
Show a Null-Result Asymmetry in a Matched-Vignette Benchmark*. Zenodo
working paper (not peer reviewed).
[Version DOI 10.5281/zenodo.18867694](https://doi.org/10.5281/zenodo.18867694) ·
[All versions](https://doi.org/10.5281/zenodo.18867693) ·
[BibTeX](CITATION.bib) · [Citation file](CITATION.cff) · [CC BY 4.0](LICENSE.md)

[Publication folder](https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/asymmetric-burden-of-proof) ·
[Resumen en español](https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/asymmetric-burden-of-proof#resumen-en-espa%C3%B1ol) ·
[Reading PDF](https://hermes-labs.ai/papers/asymmetric-burden-of-proof.pdf) ·
[Research Playground](https://hermes-labs.ai/research/playground#the-asymmetric-burden-of-proof) ·
[Related taxonomy, Mode 1](https://doi.org/10.5281/zenodo.19042469)

[Article metadata](metadata.json) · [CodeMeta](codemeta.json) ·
[Zenodo metadata](.zenodo.json) · [Machine-readable summary](llms.txt)
