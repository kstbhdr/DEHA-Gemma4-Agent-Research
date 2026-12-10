# When Official Leaderboards Mislead: My Experience in the Gemma 4 Developer Agent Competition

**A participant's account and a request for an evidence-based review — 10 December 2026**

I participated in the Google-sponsored Gemma 4 Developer Agent competition on Kaggle as an independent developer from Türkiye. I invested weeks of engineering effort, personal computing resources, and time in developing a small-model coding agent.

I am publishing this account because I believe the reliability of evaluation feedback is fundamental to the fairness of AI competitions. My concern is not that private evaluation results were hidden. My concern is whether the public evaluation provided a sufficiently reliable basis for decisions that ultimately determined eligibility for a $10,000 prize.

## What happened

The Small Model category offered a $10,000 prize. During the competition, my earlier Gemma E4B submission received a displayed Public Leaderboard score of 0.06. At the time, leading Small Model submissions displayed 0.12 and numerous competing submissions displayed 0.10.

Based on that official feedback, my earlier architecture appeared substantially less competitive. I continued developing alternative approaches rather than manually selecting that submission for the final evaluation.

After the deadline, the historical Private scores became visible. The results were striking:

| Submission or benchmark | Displayed Public score | Displayed Private score |
| --- | ---: | ---: |
| Earlier E4B agent | 0.06 | 0.12 |
| Later E4B agent | 0.06 | 0.01 |
| Published Small Model leading score (December 4 snapshot) | — | 0.08620 |

The two E4B submissions were indistinguishable at the displayed public-score precision, yet their displayed private scores differed by a factor of 12.

My earlier submission's displayed private score was approximately **39% higher than the published leading score**:

```text
(0.12 / 0.08620 - 1) × 100 ≈ 39.21%
```

This calculation compares displayed scores, not verified unrounded scores. Neither of my two submissions was selected for the final leaderboard. I acknowledge the published requirement that a Small Model entry be one of the team's selected final submissions. I am not claiming that my historical result automatically qualified for the prize, nor that it was necessarily the highest score among all historical Small Model submissions.

## The central issue: reliance on official feedback

**I did not disregard the official evaluation feedback. I relied on it.**

The absence of a manual selection is not in dispute. The question is why that selection appeared unreasonable at the time.

There is a substantial difference between a public evaluation that imperfectly predicts hidden performance and one whose uncertainty is so consequential that participants may abandon otherwise competitive architectures. My experience raises the question of where this competition fell on that spectrum.

The published competition rules describe the Public Leaderboard in terms of a representative sample of the test data. I would like the organizers to explain how that representativeness was assessed for small models and for the decisions participants were expected to make.

In addition, Small Model entries did not have a dedicated final selection slot. This design may have compounded the risk of relying on a noisy public score, particularly for teams developing models in more than one category.

A hidden Private Leaderboard is a legitimate and important safeguard against overfitting. However, defending its confidentiality does not answer questions about the reliability of the public evaluation signal. Both principles matter.

## What the organizers have said

On December 5, I submitted formal appeals to Kaggle Support and Google Research. On December 8, a Kaggle representative replied that my team had not manually selected a submission and was therefore ineligible for the Small Model Prize. The response emphasized the importance of keeping the Private Leaderboard hidden.

I acknowledged the selection requirement and sent a follow-up asking four specific questions about evaluation design. As of this writing, I have not received a substantive response addressing those questions.

On December 9, I also contacted Google's legal-notices mailbox. Its automatic response explained that the mailbox is intended for formal contractual legal notices. That response was not a determination on the merits of my complaint.

## Questions that deserve a substantive answer

1. Was the Public-to-Private score correlation evaluated before the competition launched?
2. Was the Public split sufficiently representative, particularly for smaller models?
3. Was the impact of evaluation variance on submission selection considered when designing the Small Model Prize rules?
4. Why was no dedicated submission selection slot provided for the Small Model category?

I would additionally welcome an explanation of how automatic selection was applied, how score uncertainty was measured, and whether the public evaluation's ranking stability was assessed across model sizes.

## What the evidence does and does not establish

My two submissions constitute a case study, not a statistically representative sample of the competition. Equal rounded public scores do not necessarily imply exactly equal underlying scores. A public/private discrepancy can arise naturally from finite samples, different task difficulty, stochastic inference or other factors; it does not by itself prove an unrepresentative split, deliberate misconduct, or a rule violation.

A full assessment should use all available historical submissions and, where possible, task-level outcomes. It should examine:

- Pearson, Spearman and tie-aware rank correlations across model sizes and teams;
- score precision, paired task-level uncertainty and repeated-run variance;
- public-to-private ranking reversals and selection regret;
- the consequences of the shared final selection slots for Small Model participants;
- the exact scores and technical eligibility of historical submissions under comparable evaluation conditions.

The retrospective highest score is not necessarily an unbiased estimate of generalization or an automatic replacement for the official winner. Selecting the best result after private scores are disclosed creates its own fairness and multiple-comparison problems. A remedy would require an independently justified finding of systematic shortcomings and a uniform review procedure.

I have published an accompanying statistical notebook that documents my case, its limitations, and a proposed analysis framework. It does not claim to have measured competition-wide correlations without the necessary data.

## A fair remedy

I am not asking Google or Kaggle to withdraw another participant's prize. Participants who followed the published selection rules deserve fair treatment.

I am asking the organizers to:

- Verify my earlier submission's exact private score, model configuration, timestamp, compliance and comparability with the published Small Model scores.
- Independently assess the public evaluation methodology and publish the findings, including relevant uncertainty estimates.
- If systematic shortcomings are established, conduct a uniform retrospective review of all otherwise-eligible pre-deadline E2B/E4B submissions.
- If that review confirms that my submission achieved the highest legitimate historical Small Model score, consider an **additional $10,000 corrective award** and official recognition, without withdrawing the existing winner's award.
- Provide a reasoned written response addressing the outstanding technical questions.

Historical private scores are already visible for my submissions. If the corresponding records exist for other submissions, an initial retrospective analysis may be possible without additional inference runs.

## Why this matters beyond one prize

For an independent researcher, $10,000 is not just a number on a competition page. It can fund GPU time, model API access, experiments, and participation in future engineering challenges. The opportunity cost of an unreliable selection signal can extend well beyond the competition itself.

This experience has changed how I approach subsequent competitions. I now treat public leaderboard scores as noisy measurements rather than definitive evidence that an architecture is inferior. I place greater emphasis on independent validation, preserving promising checkpoints, and measuring uncertainty.

Nevertheless, better participant-side validation is not a substitute for transparent and well-designed competition evaluation.

Participants are responsible for their submission choices. Organizers should also be accountable for the quality and reliability of the evaluation framework supporting those choices.

**Protecting competition integrity means examining both participant compliance and evaluation reliability.**

## References and supporting analysis

- [Gemma 4 Developer Agent competition](https://www.kaggle.com/competitions/gemma-4-developer-agent)
- [Official competition rules](https://www.kaggle.com/competitions/gemma-4-developer-agent/rules)
- [Published Small Model Leaderboard](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard)
- [Gemma 4: When Public Leaderboards Mislead — statistical analysis notebook](https://www.kaggle.com/code/bahadirkusat/gemma-4-when-public-leaderboards-mislead)

Original score screenshots and correspondence have been retained and can be supplied to appropriate reviewers. Private correspondence and personal contact information are not reproduced here.

This is my account as a competition participant and a request for investigation, not a finding of legal wrongdoing. I welcome corrections, reproducible evidence, and a substantive response from the organizers.

— Bahadir Kusat
