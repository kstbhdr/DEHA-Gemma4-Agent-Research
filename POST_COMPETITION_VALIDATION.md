# Post-Competition Validation — December 13, 2026

**Supplementary research note.** This document records results disclosed after the original Paper Track submission deadline. It does not revise the original manuscript, change historical experiments, or constitute a new competition entry.

## Official hidden-test observations

The following scores and statuses are transcribed from the author's Kaggle submission history supplied on December 13, 2026. Scores are displayed values, not independently verified unrounded scores. Column order is interpreted as Private then Public, consistent with the previously documented E4B submission.

| Historical submission | Architecture indicated by submission description | Status | Public | Private |
| --- | --- | --- | ---: | ---: |
| DEHA-Agent v5-surgical (E4B) | 4096 thinking budget, atomic py_compile gate; author identifies it as the sequential multi-agent DAG family | Succeeded | 0.06 | 0.12 |
| DEHA 31B Runtime-v4 | One execution-first Fixer–QA pass, compact prompts, 3 min / 24 calls, source-only diff | Succeeded | 0.13 | 0.12 |
| DEHA 31B v3 hotfix | Initial issue/context and runtime hotfix, 10 min / 50 calls; exact topology not established from the label | Notebook Timeout | — | — |
| DEHA 31B-QAT FastSafe-v3 | Single Fixer → QA, 12K thinking, 11 min / 55 calls | Notebook Threw Exception | — | — |
| DEHA 31B-QAT Parallel-v2 | Parallel Fixer A and Fixer B, then QA, 30 min / 110 calls | Notebook Timeout | — | — |

The E4B result of **0.12 Private** exceeds the published Small Model leading score of **0.08620** (December 4 snapshot) by approximately **39.2%**, comparing displayed scores. The author reports that the E4B submission was not selected for final scoring and was not eligible for the prize. This is a historical result, not an official winning position.

At displayed precision, the E4B historical submission also matched the successful 31B Runtime-v4 submission on the Private split (0.12 versus 0.12), despite the different model scale and orchestration. The latter should not be mistaken for a direct scale-controlled comparison.

## Relationship to the original architecture study

The pre-deadline manuscript describes a sequential E4B topology with a standalone Planner, Coder A, Coder B, and QA Judge, and reports exploratory budget starvation when a standalone planner is used at 31B scale. An execution-first Fixer → QA topology was adopted for the larger model.

The archived [E4B v5.8 compile-gate configuration](configs/e4b-dag/submission_swegemma_v5_8_compile_gate/) explicitly implements a four-stage sequential iteration inside a loop, and uses the E4B QAT model with a 4096-token thinking budget (see [Coder A YAML](configs/e4b-dag/submission_swegemma_v5_8_compile_gate/coder_a.yaml)). The [run21 notes](experiments/run21/NOTES.md) document mechanical syntax/import gates. This is a close architectural match to the author's description of v5-surgical, not a verified byte-identical copy of the historical scored ZIP. The exact historical submission ID and archive checksum are still needed to establish that provenance.

The successful 31B Runtime-v4 label describes a single Fixer–QA pass, consistent with the execution-first architecture family in the [archived 31B single-fixer design](configs/31b-single/submission_swegemma_31b_base/). Its shorter budget and compact prompts make it a different configuration from the local run35 experiment.

The repository also contains a genuinely topology-matched pair of reconstructed parallel configurations:

- [E4B Parallel-v2](configs/31b-parallel/submission_kaggle_e4b_parallel_v2/)
- [31B Parallel-v2](configs/31b-parallel/submission_kaggle_31b_parallel_v2/)

Both use parallel Fixer A / Fixer B followed by QA; the [reconstruction note](research/submission_kaggle_31b_parallel_v2.RECONSTRUCTION.md) describes the E4B sibling as the same reconstructed package with model IDs changed and no adapter. Neither the 0.12 E4B v5-surgical result nor the successful 31B Runtime-v4 score should be attributed to this parallel pair. The listed 31B Parallel-v2 submission timed out; no official score for the E4B parallel sibling has been established here.

## Interpretation and limitations

These observations provide additional evidence of competitive hidden-test performance for the author's small-model architecture family and demonstrate that a compact execution-first 31B design completed official evaluation. They are consistent with the manuscript's scale-dependent orchestration hypothesis, which was documented before private scores were disclosed.

They do not independently establish a causal advantage of the four-stage DAG over other E4B topologies, a general model-scale effect, or statistical equivalence of E4B and 31B. Model scale, topology, time/tool budgets and prompts differ. Timeout and exception statuses do not establish the cause of failure or imply zero scores. A matched-budget, repeated-run comparison and exact submission provenance remain necessary.

## Sources

- [Original Paper Track manuscript](paper/DEHA_Gemma4_Paper_Track_v3_Ready.md)
- [Original Kaggle writeup](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/multi-agent-topologies-and-chain-of-thought-collap)
- [Kaggle submission history (account access required)](https://www.kaggle.com/competitions/gemma-4-developer-agent/submissions)
- [Published Small Model leaderboard](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard)
- [Recorded local experiments and provenance](research/PROVENANCE.tsv)

The historical manuscript and recorded experimental artifacts remain unchanged.
