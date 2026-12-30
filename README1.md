# HLO-Adaptive-Recommender

Research code and experimental data for **An Ontology-Based, Context-Aware Educational Resource Recommender for Medical Residents: Semantic Retrieval and Dynamic Adaptation**.

The framework combines HLO-based semantic retrieval, LLM-assisted request interpretation, Bayesian Knowledge Tracing (BKT), and adaptive resource ranking.

## Download

[Research package — v1.0](./HLO-Paper2-v1.0%20%285%29.zip)

The archive contains the following materials:

| Directory | Contents |
| --- | --- |
| `src/` | Framework implementation |
| `data/`, `datasets/` | HLO, synthetic resource catalogs, request datasets, and simulated learner histories |
| `configs/`, `protocol/` | Experimental configurations and seeds |
| `artifacts/` | Recorded outputs and evaluation results |
| `tools/`, `verification/` | Analysis and result-verification scripts |
| `tests/` | Selected implementation tests |

## Verify the results

Download and extract the archive. From the extracted `HLO-Paper2` directory, run the following command using Python 3.12:

```bash
python verification/run_checks.py
```

The verification uses recorded experimental outputs and the Python standard library. It requires no external API, GPU, or model checkpoints. The expected final message is `ALL PASSED`.

The package supports verification of recorded results; model checkpoints and full training and inference environments are not distributed. All evaluation requests, resources, and learner histories are synthetic. File-integrity information and third-party provenance are included in the archive.
