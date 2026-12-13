# Post-Competition Validation — December 13, 2026

**Supplementary research note.** This document records results disclosed after the original Paper Track submission deadline. It does not revise the original manuscript, change historical experiments, or constitute a new competition entry.

## From a leaderboard-leading small-model architecture to a 31B runtime bottleneck

The central finding of our original Paper Track study was **Scale-Dependent Topology Inversion**: an agent topology that works well for a smaller model does not necessarily transfer effectively to a larger model under a fixed execution budget.

The post-competition results make this finding particularly relevant. Our non-LoRA Gemma-4-E4B v5-surgical architecture achieved a displayed Private score of **0.12**, approximately **39.2% above the published Small Model leading score of 0.08620**. The same E4B result also matched our successful 31B submission at the displayed Private-score precision.

This is not simply a story of model size versus accuracy. It is a story of architecture, deliberation, and operational feasibility:

1. **E4B — specialized sequential orchestration.** The four-stage Planner → Coder A → Coder B → QA design distributes localization, patch generation and verification across specialized roles. The local benchmark and the historical official result provide complementary evidence that this architectural family can be effective at small-model scale.
2. **31B — transferring the small-model pipeline.** During development, the author repeatedly encountered timeouts when transferring the E4B pipeline and its more elaborate orchestration to 31B. The original manuscript (§4.1) documents a concrete mechanism in preliminary experiments: the standalone planner exceeded its instructed 12-call limit and exhausted all 58 shared tool calls in read-only exploration before a coder could make an edit. Section 4.4 also reports that 31B frequently generated 7,000–8,000 thought tokens per turn with thinking budgets of at least 12,288, whereas E4B typically used substantially shorter deliberation. Extra stages and longer deliberation therefore consumed execution headroom needed for repair and verification.
3. **31B — simplification to fit the official runtime.** The successful Runtime-v4 submission removed the standalone planner, used one compact Fixer → QA pass and restricted each task to 3 minutes and 24 calls. It completed official evaluation, unlike the earlier timeout submissions shown below. This was a practical shift from a richer orchestration design to one that could finish within the evaluation environment.
4. **The cost of runtime feasibility.** The author reports that this aggressive simplification sacrificed expected repair performance relative to the richer 31B designs developed locally. The larger model's potential was not fully realized within the compressed runtime. Locally, the 31B single-fixer system resolved 10/20 tasks with 15 minutes and 58 calls, while the expanded parallel system resolved 13/20 with 30 minutes and 110 calls. The compact official Runtime-v4 returned 0.12 Private. These are different configurations and test sets: the local 50–65% resolution rates cannot be directly subtracted from the official 0.12 score, and the timed-out official attempts have no measured score. Thus, a numerical private-score drop caused by simplification cannot be established from the available evidence. The observed result is a runtime–quality trade-off hypothesis, not a measured causal effect.

**The engineering implication:** increasing model capacity without adapting the execution topology and budget can make an otherwise promising agent operationally infeasible. Conversely, compressing the topology to meet runtime constraints can restrict the larger model's opportunity to exploit its capabilities. Our small-model architecture's strong historical Private score and the subsequent 31B runtime failures and recovery reinforce the original research question; they do not establish a controlled cross-scale causal comparison.

The transfer history above is the author's retrospective account. The individual Kaggle timeout records establish failure to complete, not the exact cause of each failure; the precise architecture of every timed-out ZIP has not been independently reconstructed.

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

These observations provide additional evidence of competitive hidden-test performance for the author's small-model architecture family and demonstrate that a compact execution-first 31B design completed official evaluation. They are consistent with the manuscript's scale-dependent orchestration hypothesis, which was documented before private scores were disclosed. In particular, the observed progression from repeated 31B runtime failures to a completed compact execution-first submission motivates explicit runtime-aware orchestration rather than assuming that a small-model pipeline scales unchanged.

They do not independently establish a causal advantage of the four-stage DAG over other E4B topologies, a general model-scale effect, or statistical equivalence of E4B and 31B. Model scale, topology, time/tool budgets and prompts differ. Timeout and exception statuses do not establish the cause of failure or imply zero scores. A matched-budget, repeated-run comparison and exact submission provenance remain necessary.

## Sources

- [Original Paper Track manuscript](paper/DEHA_Gemma4_Paper_Track_v3_Ready.md)
- [Original Kaggle writeup](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/multi-agent-topologies-and-chain-of-thought-collap)
- [Kaggle submission history (account access required)](https://www.kaggle.com/competitions/gemma-4-developer-agent/submissions)
- [Published Small Model leaderboard](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard)
- [Recorded local experiments and provenance](research/PROVENANCE.tsv)

The historical manuscript and recorded experimental artifacts remain unchanged. This dated addendum is supplementary only and is not part of the original judged submission.
