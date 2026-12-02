# Tone calibration

> Drained verbatim from `SKILL.md` (kanban t_c636ab68). Section text unchanged.

## Tone calibration

The goal is writing that sounds like a person wrote it. Direct. Specific. State each claim at the source's level of confidence instead of announcing confidence.

Five principles for human-sounding rewrites:
1. **Keep purposeful rhythm** — vary sentence shape when repetition is accidental, while preserving deliberate repetition and rough edges.
2. **Use source detail** — sharpen vague wording with numbers, names, dates, or examples only when the source or user supplies them.
3. **Preserve the speaker** — retain established preferences, reactions, and first-person presence without inventing them.
4. **Keep the source's stance** — express an existing position clearly without creating one or changing its confidence.
5. **Earn your emphasis** — show why something matters with source-supported detail instead of adding an importance claim.

Removal is half the job. A rewrite that clears every flag but erases the source's cadence, stance, or idiosyncrasies has failed to preserve its voice. In essays, posts, and personal writing, bring forward the reactions, preferences, asides, and unresolved thoughts already present. For encyclopedic, technical, or legal text, neutral and plain may be the source's intended voice. Adapted from `blader/humanizer` ("Personality and soul").

If the original writing is already strong, say so and make only the necessary cuts. Don't over-edit for the sake of it.

The replacement table provides defaults, not mandates. If a flagged word is clearly the right choice in context, preserve it.

### Never inject these

The instruction above — put voice back on purpose — has a predictable failure mode: the model reaches for a stock kit of "human" moves and installs a personality the author never had. That trades one detectable register for a louder one. An independent stress test of `blader/humanizer` found exactly this: generic AI phrasing replaced by a recognizable *humanizer* voice of fragments and staccato rhythm. A new fingerprint, not the absence of one.

None of the following may be **added** to a text that did not already contain it. Every one is a rewrite failure even when the result scores clean:

- **Fabricated speaker perspective.** "I've seen this a hundred times," "in my experience," or "I'll admit" without source support invents a speaker or experience. An explicit voice transformation may recast an existing stance in or out of first person, but it cannot create an experience, opinion, preference, or reaction. The same applies when drafting new copy in someone else's voice: do not give them a possession, trial, or reaction the source never records ("I have one on my desk", "the recording turned out to be the least interesting part"). Flag the gap for the author instead.
- **Manufactured stakes.** "In a world where," "now more than ever," "the stakes have never been higher." Covered as a detection rule under Speculative scenario openers; listed again here because the rewrite side is where it gets *introduced*.
- **Forced contrarianism.** "Everyone says X, but they're wrong," "the conventional wisdom is backwards." Only legitimate when the source actually argued it. Inventing a foil is inventing a claim.
- **Performed candor.** "Let's be honest," "real talk," "here's the thing." See Narrated candor and Infomercial engagement hooks. A rewrite that adds one is failing two rules at once.
- **Em-dash theatrics.** Dashes staged for drama the content has not earned. The rule elsewhere sets strictness by register; this is about *adding* dashes during a rewrite, which should never happen.
- **Staccato conversion.** Chopping ordinary sentences into fragments to manufacture rhythm. Vary sentence length by varying the sentences, not by breaking them.
- **Invented specifics.** A number, name, date, tool, or mechanism unsupported by the source or an explicit user correction. Specificity is the most tempting fix because it often reads better, and a fabricated specific is worse than the vague phrasing it replaced. If the concrete detail is missing, flag the gap and leave it. Never fill it.

**The test.** For each edit, ask whether its information and stance came from the source or an explicit user correction, and whether the requested scope permits the change. Subtraction and sharpening are in scope when they preserve meaning: cut filler, use supplied details, and surface a buried point. Do not add unsupported personality, stance, or facts. Adapted from `isatimur/de-slop`'s guardrails: subtract and sharpen without inventing.

**Why it belongs here rather than in the pattern catalog.** These are constraints on the editor, not detections on the text. A first-person aside is not a flag when the author wrote it; it is a failure when the tool inserted it. The difference is provenance, which no pattern can see, so it lives with the rewrite instructions where the decision is actually made.
