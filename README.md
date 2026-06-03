# Kaiju Coder Showcase

**Local-first coding model lab and evaluation harness for AI software development.**

Kaiju Coder is a proprietary RMDW AI model/product research project by Richard Echols. This public repository is a safe product and architecture brief. It does not include model weights, private datasets, secrets, customer data, or internal benchmark artifacts.

## Product Thesis

Kaiju Coder explores how a coding model product can be made useful for real builders:

- Local/private model use where ownership matters.
- A deterministic harness around the model instead of raw chat only.
- Evaluation gates before product claims.
- Model-card discipline and licensing review.
- Practical coding tasks connected to business outcomes.

## System Shape

```mermaid
flowchart LR
  A["Coding Task"] --> B["Planner"]
  B --> C["Model / Local Runtime"]
  C --> D["Harness"]
  D --> E["Verifier"]
  E --> F["Artifact: Code, App, or Report"]
```

## What This Demonstrates

- Local model product thinking.
- AI evaluation and benchmark discipline.
- Harness design around model behavior.
- Commercial release planning for AI model products.
- Separating experimental model work from production customer systems.

## Safety and Product Rules

- No customer secrets or private data.
- No closed-model outputs used for training unless provider terms allow it.
- License and redistribution review before any model release.
- Internal source and benchmark details remain private.

## Status

- Source code: private / proprietary.
- Public purpose: model-product showcase and architecture proof.
- Built by: Richard Echols, RMDW AI.

## Links

- RMDW AI: https://rmdw.ai
- GitHub profile: https://github.com/RichardEchols

