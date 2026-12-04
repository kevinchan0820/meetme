# Evaluation

These are test prompts and expected behaviors for meetme v0.1.1. All examples are fictional. No actual personal profile should be stored here.

Run each case in a fresh AI session with the skill and, for comparison, in a fresh session without it. Follow the Anthropic Skill Creator method. For multi-turn cases, provide the same user replies to both runs. Assess the actual transcript and exported profile against each expectation in [evals.json](evals.json). Do not award credit for claims of compliance without matching behavior.

Also test native UI on each intended host: selection, skipping, editing, batch submission, preview, explicit export approval, and transfer into a new session. Record failures and repeat the test after fixes. Actual human usability and cross-host behavior require separate verification.

## Current evidence

The package is a public preview. Read [author walkthroughs](author-walkthrough.md) for example responses and the rationale for the revision. These are author-written examples, not independently executed model outputs. Structural validation and exact remote readback are performed by the author; independent model runs, with/without-skill benchmarks, native UI tests and human review are pending. No benchmark or efficacy claim is made.

## Sources

- [Anthropic Skill Creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator)
- [Agent Skills specification](https://agentskills.io/specification)
