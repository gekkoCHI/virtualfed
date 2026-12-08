# VirtualFed: a virtual FOMC for measuring monetary policy disagreement

VirtualFed simulates the voting members of the Federal Open Market Committee with large language
models. It uses the simulation to measure **latent disagreement**: how likely each voter was to
object to the policy decision, at every scheduled FOMC meeting from 1996 to 2025, whether or not
anyone formally dissented. Aggregated across the voters at a meeting, this gives a
**monetary policy uncertainty (MPU) index** built from the policymakers themselves rather than from
market prices or newspaper text.

This repository presents the design of an ongoing research project (working paper in progress):
the agent roles, the extraction codebook and the pipeline configuration. The code, data and paper
are kept private for now.

## How it works

```
 public sources ──► dossiers ──► date-gated personas ──► simulated vote ──► MPU index
 (speeches,          (dated        (only what was          (each voter:       (per meeting)
  testimony,          claims,       published before        P(formal
  minutes, ...)       sources)      meeting T)              dissent))
```

1. **Evidence, not memory.** For every policymaker (governors and all 12 regional presidents), an
   agent pipeline (search → synthesis → coding) builds a dossier of dated claims, each with a
   source URL, an archived copy and a publication date. A second model codes every dossier
   independently for intercoder reliability.
2. **Strict date gate.** For meeting *T*, a voter's persona uses only material **published before
   *T***, gated on publication date rather than event date. An automated auditor must pass before
   any simulation run.
3. **The simulated vote.** Each voter sees the pre-meeting briefing (Beige Book, staff forecasts),
   their persona evidence and the proposed directive, and reports the probability that they
   formally dissent. From 2008-12 on, the proposed directive includes its balance-sheet
   instructions (asset purchases, reinvestment, runoff), copied verbatim from the meeting's adopted
   directive.
4. **A ladder of models that isolates each channel:**

   | Rung | What the model sees | What it isolates |
   |---|---|---|
   | M0 | nothing (random draw) | chance |
   | M1 | macro data only, identity-blind | noise floor |
   | M2 | the voter's name only | what the model already "knows" about the person |
   | M3 | name + dated persona evidence | the main measure |
   | M3' | persona evidence, no name | the evidence channel alone |
   | M4 | M3 + colleagues' statements, Chair first | deliberation and herding |

5. **Frozen, verifiable prompts.** Prompt templates are hash-frozen; every run verifies the hash
   and a fingerprint manifest of every prompt before it starts.

## Guarding against "the model already knows the answer"

LLMs are trained on the very FOMC history being simulated. The project treats this as the central
threat and pre-registers seven contamination tests, including name-swap probes, training-cutoff
probes and post-cutoff holdout meetings.

Evaluation follows the same discipline. Dissents are rare (about 4.5% of votes), so raw accuracy is
never reported. An always-"no dissent" rule would already score about 95%. Results are judged on
dissent-class PR-AUC, F1 and balanced accuracy, always against an always-YES baseline and a
logistic regression on biography and past dissents.

## Models

The same frozen prompts run across several model families: local open-weight models
(Qwen2.5-7B, and Qwen3.8-27B with reasoning on, served on a home GPU station, see
[dual2080ti-27b](https://github.com/gekkoCHI/dual2080ti-27b)), and API models (DeepSeek V4-Flash,
GPT-4o mini, Claude). The local reasoning runs are seeded and were verified to reproduce
byte-for-byte; checkpointing after every call lets multi-day runs stop and resume.

## Repository layout

| Path | Contents |
|---|---|
| `agents/` | Specifications for the agent roles (searcher, synthesizer, coder, date-gate auditor, ...) |
| `codebook/` | Extraction codebook and the tiered source universe |
| `configs/pipeline.yaml` | Single source of truth for models, cutoffs, seeds and gates |

## Data

The research data are not distributed here. That covers the dossiers, archived sources, briefings,
run outputs and the licensed market data used in the asset-pricing tests. FOMC minutes, statements and Beige Books are public at
[federalreserve.gov](https://www.federalreserve.gov/monetarypolicy/fomc_historical.htm).

## Status

Working paper in progress.
