# What this skill is and isn't

> Drained verbatim from `SKILL.md` (kanban t_c636ab68). Section text unchanged.

## What this skill is and isn't

These rules and the project's detector are calibrated for English; applying them to another language requires language-specific rules and evidence.

This is a **writing-quality tool**, not a verdict. The patterns flagged here are statistically more common in LLM output, but humans on autopilot — especially writing under deadline pressure, in unfamiliar genres, or in a second language — produce the same shapes. An independent audit of seven widely used AI detectors found an average false-positive rate above 60% on 91 TOEFL essays by non-native English writers (Liang et al., Stanford, *Patterns* 2023). A 2025 evaluation found the commercial detectors it tested far more accurate, but its open-source baseline, RoBERTa-base, flagged between 31% and 78% of human-written passages as AI, depending on genre, even with its threshold optimized for each genre (Jabarian & Imas, BFI Working Paper 2025-116, 2025). Detection can also be evaded: paraphrasing guided by one detector (OpenAI-RoBERTa-Large) cut the true-positive rate at a 1% false-positive rate by an average of 87.88% across the neural, watermark-based, and zero-shot detectors tested (Cheng et al., arXiv:2506.07001, 2025).

The patterns are useful as a signal — both for cleaning up your own writing and for assessing whether a piece reads as AI-generated. Just don't make them the sole basis for a consequential decision (academic integrity, hiring, publication, attribution). Several rules here also fire on second-language writing, deadline-pressed humans, and technical genres that compress vocabulary by design. Pair the signal with context: who wrote it, what genre, what the writer's normal voice looks like, what other evidence you have.

Check vocabulary repetition in context. In a [matched school essay sample](https://github.com/conorbronsdon/avoid-ai-writing/tree/main/evals/l2-persuade/2026-11-29), the low-diversity rule fired more often for English learners. Never use it alone to infer authorship or pressure a writer to swap accurate terms for synonyms.

<!-- reference-loading:start -->
Before auditing or rewriting any text, read [references/patterns.md](references/patterns.md) in full. It contains the word tiers, pattern catalog, and context/voice profiles. These rules and their exceptions are required for quick passes as well as full audits. Resolve bundled command and example paths from this skill directory.
<!-- reference-loading:end -->
