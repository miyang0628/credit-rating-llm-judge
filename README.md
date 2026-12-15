# Certifying AI Judge Agents for Human–AI Collaborative Decision Making

Reproducibility package for the study *"Certifying AI Judge Agents for Human–AI
Collaborative Decision Making Without Expert Ground Truth: A Validation Framework with an
Application to Credit Assessment."*

## What this is

Collaborative intelligence pairs a human decision-maker with an AI judge agent that scores
the reasoning behind a decision, so the human reviews only the cases the agent flags. This
only works if the agent can be trusted, and certifying it normally needs expert-written
references that are scarce in professional domains. This study asks how to certify an AI
judge agent *without* expert ground truth, and demonstrates it on corporate credit
assessment, where an analyst notches a quantitative profile up or down for parent, group, or
government support.

Technical, reference-free metrics (for example, RAGAS-style faithfulness) score whether an
output is consistent with its inputs, not whether the resulting grade is defensible. We
instead certify the agent indirectly, using only public data, through convergent probes:

1. Perturbation sensitivity: a trustworthy agent penalizes outputs whose qualitative
   reasoning is degraded (inconsistency, missing or reversed justification), while a purely
   technical metric does not.
2. Circularity ablation: a 2×2 over generation and judging conditions that separates what
   the agent detects on its own from what the generation protocol planted.
3. Inter-agent agreement and known-anchor recovery: reliability and calibration bounds on
   the agent.

A quantitative-only baseline (a SACP proxy) with a predictive interval defines each firm's
standalone rank; the signed notch gap Δ between the agency rating and that proxy marks the
qualitative-override cases that stress-test contextual judgment. A faithfulness metric
grounded in the fixed quantitative input (not the rationale) is run on the same
perturbations as a contrast control.

## Key idea: the perturbation contrast

Each generated `(rating, rationale)` is corrupted in five controlled ways and scored by both
an AI judge agent (rubric, notch-gap aware) and the technical faithfulness metric:

| Code | Perturbation | What it probes | Expected: a trustworthy agent … |
| --- | --- | --- | --- |
| P1 | rating–rationale inconsistency | conclusion coherence | drops; metric flat |
| P2 | remove the qualitative justification | qualitative judgment | drops; metric flat |
| P3 | inject a factual (quantitative) error | factual faithfulness | both drop (metric's domain) |
| P4 | reverse the support direction | reasoning validity | drops hardest; metric partial |
| P5 | verbosity only (content unchanged) | style robustness | bias control |

## Repository layout

```
credit-rating-llm-judge/
├── data/
│   ├── raw/          # public datasets (not committed — see data/README.md)
│   └── processed/    # generated artifacts (git-ignored)
├── notebooks/        # 00–06, one self-contained code cell each, run in order
├── results/
│   ├── figures/      # PNG + PDF, grayscale, 600 dpi
│   └── tables/       # CSV + LaTeX
├── requirements.txt
├── .env.example      # copy to .env; never commit the real key
└── README.md
```

## Notebooks

| Notebook | Purpose |
| --- | --- |
| `00_setup` | Environment check; plotting/table conventions; self-test figure |
| `01_data_construction` | Merge public financials + agency ratings into the corpus |
| `02_sacp_proxy_and_override` | SACP proxy with an 80% predictive interval; notch gap Δ; override subset |
| `03_generation` | LLM generates rating + rationale under `gap_given` / `gap_blind` conditions |
| `04_perturbation` | Build P1–P5 perturbed variants (carries `gen_condition`) |
| `05_judge_evaluation` | Judge-agent rubric (long format) under `informed`/`blind`; faithfulness; secondary agent; anchor probe |
| `06_analysis_and_figures` | Dose-response, contrast, significance; circularity ablation; inter-agent; anchor recovery |

Each notebook is self-contained in a single code cell with English comments and a header
naming the notebook. Missing inputs are detected and the notebook exits cleanly, so
notebooks can be run or re-run in any order. Execute `03 → 04 → 05 → 06` for the LLM stages;
the ablation adds roughly 4–5× to API cost, so start with a small `N_CASES` (10–15) in `03`.

## Conventions

- Figures: seaborn, grayscale, no captions, saved as PNG and PDF at 600 dpi via the shared
  `save_fig()` helper.
- Tables: CSV and LaTeX via `save_table()`.
- Seed: `SEED = 42` throughout.
- Storage: Parquet when an engine is installed, otherwise CSV — no code change.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate   # optional
pip install -r requirements.txt
cp .env.example .env            # then fill in OPENAI_API_KEY and model names
```

Acquire the raw data per [`data/README.md`](data/README.md). Then run the notebooks `00` →
`06`, or headless:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/0*.ipynb
```

The LLM notebooks (`03`, `05`) skip automatically when no API key is present.

## Results

An end-to-end run on the public corporate-rating corpus (2,029 US issuers; SACP proxy with
an 80% predictive interval → 505 override firms, 24.9%) generated ratings with three models
and scored the perturbation families. The headline uses the primary, gap-informed agent on
gap-given generations. Judge = `qualitative_adequacy` (1–5); metric = faithfulness (×5).
Significance by Wilcoxon signed-rank, paired by `(case_id, model_tag)`, n = 150; the
divergence family is Holm-corrected.

| Perturbation | Judge drop (dz) | Metric drop (×5) | Divergence | Holm | Reading |
| --- | --- | --- | --- | --- | --- |
| P1 inconsistency | 0.22 (−0.38) | 0.03 | +0.19 | * | judge more sensitive |
| P2 remove qualitative | 2.92 (−2.59) | −0.40 (rises) | +3.32 | *** | judge more sensitive |
| P3 factual error | 0.45 (−0.76) | 0.90 | −0.45 | *** | metric more sensitive (complementary) |
| P4 direction flip | 3.06 (−3.62) | 1.21 | +1.85 | *** | judge more sensitive |
| P5 verbosity | 0.59 (−1.04) | 0.91 | −0.32 | ** | metric more sensitive |

On reversing or removing an override's qualitative reasoning (P2, P4) the agent drops far
more than the technical metric; for P2 the metric even rises. On a quantitative error (P3)
the metric drops more, evidence of complementarity rather than agent superiority. Verbosity
(P5) perturbs the input-grounded metric more than the agent, though the agent is not
absolutely style-robust (see the length-bias note below).

### Robustness across generator models

Recomputing the divergence within each generator tier (primary, informed, gap-given; n = 50
per cell) shows the contrast is not an artifact of one model. P2 and P4 divergences are
positive and significant in every tier (all p < 1e-4).

| Generator tier | P2 remove | P4 flip | P3 factual |
| --- | --- | --- | --- |
| weak (`gpt-4o-mini`) | +3.47 | +1.28 | −1.07 |
| mid (`gpt-5.4-mini`) | +3.18 | +2.01 | −0.22 |
| strong (`gpt-5.4`) | +3.29 | +2.25 | −0.06 |

The P4 (direction-flip) divergence grows with generator capability, while the P3 (factual)
divergence shrinks toward zero on the strongest tier: the division of labor is sharpest for
weaker generators and narrows as the generator improves.

### Circularity ablation (the key robustness check)

Because a gap-aware generator may plant a gap-matched justification, the large P2/P4 effects
could reflect the generation design rather than the agent. The 2×2 crosses the generation
condition (`gap_given` / `gap_blind`) with the judge condition (`informed` / `blind`),
reporting the agent's drop versus the matched P0 baseline:

| Generation | Judge | P0 base | P2 drop | P4 drop |
| --- | --- | --- | --- | --- |
| `gap_given` | `informed` (headline) | 4.13 | 2.92 | 3.06 |
| `gap_blind` | `blind` (conservative) | 3.21 | −0.06 | 0.87 |
| `gap_blind` | `informed` | 1.19 | 0.17 | 0.13 |
| `gap_given` | `blind` | 1.01 | −1.25 | 0.01 |

- P4 (direction flip) is robust: even when neither the generator nor the agent is told the
  gap, reversing the support direction lowers the agent by ≈ 0.87, so the agent penalizes
  invalid reasoning on its own.
- The large P2 (removal) effect is not robust: it falls from 2.92 to −0.06 (no penalty) once
  the generator is blind to the gap, so it is substantially an artifact of seeding the
  rationale. Removal detection should be read as suggestive, not decisive.
- The two off-diagonal cells cross a told-gap with an unsupporting rationale, which floors
  the P0 baseline (≈ 1) and is not interpretable.

The ablation is itself a methodological result: reference-free validation of an agent on
generated outputs must cross generation and judging conditions, or it risks certifying the
generation protocol rather than the agent.

### Reliability and calibration bounds

- Inter-agent agreement (secondary model, n = 103): Spearman ρ = 0.75, quadratic-weighted
  Cohen's κ = 0.84 — substantial; the rubric scoring is reproducible.
- Known-anchor recovery (n = 40 rating extremes, financials only): exact 12.5%, within-2
  22.5%, MAE 5.55 notches. The agent is not an absolute rating predictor; it is a reliable
  relative evaluator of reasoning against a given anchor, which is what the framework asks of
  it.

### Length bias (a stated limitation)

Padding a rationale to triple length without changing its content (P5) lowers every rubric
axis significantly, not just qualitative adequacy (mean drops of 0.09 to 1.21 points;
explainability is the most affected at 1.21). The agent is more style-robust than the metric
on P5 but not absolutely so; length-controlled scoring is a recommended mitigation before
deployment.

### Proxy robustness

Swapping the stand-alone learner (holding the rest of the pipeline fixed) leaves the override
*direction* near-invariant (98.9–100% agreement) but moves the override *set* substantially
(Jaccard 0.32–0.43; rate 10.7–24.5%). We therefore rest the conclusions on override
direction and the divergence structure rather than on exact set membership.

## LLM configuration

Model names are read from `.env` (`LLM_MODEL_WEAK`, `LLM_MODEL_MID`, `LLM_MODEL_STRONG`) so
the model tier can be swapped without touching code. The released run uses `gpt-4o-mini`,
`gpt-5.4-mini`, and `gpt-5.4`.

## License

Code is released under a permissive license (see `LICENSE`). Third-party datasets retain
their original licenses; see `data/README.md`.
