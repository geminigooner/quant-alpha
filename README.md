# Quant Alpha

![Status](https://img.shields.io/badge/status-research%20prototype-blue) ![Sample](https://img.shields.io/badge/sample-n%3D15-lightgrey) ![Result](https://img.shields.io/badge/result-no%20significant%20finding%20yet-orange) ![Keys](https://img.shields.io/badge/keys-env%20only-green)

> Does narrative novelty in SEC filings predict realized volatility?
>
> Quant Alpha is a research prototype that measures how novel the narrative in a company's SEC filing is relative to its prior filings, then tests whether that novelty is associated with subsequent realized volatility.
>
> The current interface mockup is in [`index.html`](index.html) (Latent-Alpha mockup).
## Pipeline

```mermaid
flowchart LR
A[SEC filings] --> B[Narrative extraction]
B --> C[Gemma embeddings]
B --> D[Gemini embeddings]
C --> E[Novelty score vs prior filings]
D --> E
E --> F[Decision 1 judge]
F --> G[Carbon final]
G --> H[Test vs realized volatility]
```

## Models

| Stage | Component | Role |
|---|---|---|
| Embeddings | Gemma embeddings | Encode filing narrative for novelty comparison |
| Embeddings | Gemini embeddings | Second embedding view of the same narrative |
| Judge | Decision 1 judge | Adjudicates the novelty signal |
| Final | Carbon final | Produces the final score / call |
| Outcome | Realized volatility | Market outcome the score is tested against |

## Honest status

**n = 15. No significant result yet.**

This is an early, underpowered sample. Nothing here should be read as evidence that narrative novelty predicts realized volatility, and this is not investment advice. The point of publishing at this stage is to make the pipeline, assumptions, and null-so-far result inspectable before scaling the sample.

## Keys and configuration

No keys in this repo. API keys are supplied via environment variables (for example in a local `.env` file), never committed. `.gitignore` excludes `.env`, `*.key`, and `node_modules/`.

## Roadmap

- [x] Latent-Alpha mockup (`index.html`)
- [ ] Expand beyond n = 15 filings
- [ ] Pre-register novelty and realized-volatility windows
- [ ] Report effect sizes with confidence intervals, significant or not
- [ ] Wire the mockup to the live Gemma + Gemini + Decision 1 + Carbon pipeline
- [ ] Publish replication data and scoring code
