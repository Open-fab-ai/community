# OpenFab — Trustworthy software in the age of AI authorship

- **Venue:** TODO Group / OSPO — Agentic AI Working Group
- **Date:** June 30, 2026
- **Speaker:** Chris Xie — Head of Open Source Strategy, Futurewei
- **Deck:** [OpenFab_TODO_WG_June30.pdf](OpenFab_TODO_WG_June30.pdf)

## Abstract

As AI- and agent-generated code enters open-source supply chains, existing provenance
(committer identity, SLSA build provenance) records *who pushed* — not *how the code was
made*: human-vs-AI authorship, the model, the prompt, the acceptance contract that was
checked, and the human sign-off. Some projects are responding by banning AI contributions
outright for lack of provenance.

OpenFab closes that gap with a signed `openfab/generation` predicate — an AI Bill of
Materials — so projects can **govern** AI contributions instead of banning them, without
changing how anyone writes code. Apache-2.0 and vendor-neutral.

## Links

- Generation predicate (AI-BOM) spec: https://open-fab.ai/attestation/generation/v0.1
- Project & reference implementation: https://github.com/Open-fab-ai/openfab
- WG meeting notes: https://github.com/todogroup/working-groups/blob/main/wg-agentic-ai/meeting-notes.md
