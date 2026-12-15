---
name: presentation-storyboard
description: Write or interpret a tool-independent presentation storyboard, a markdown file that specifies what an audience should understand, feel, and do, beat by beat, so any presentation tool or workflow can produce equivalent presentations. Use when asked to plan, define, storyboard, or outline a presentation or talk, or when given a storyboard file to turn into slides, a deck, a document, or a script.
---

# Presentation Storyboard

A storyboard defines a presentation by its **intended effect on the audience**. Two presentations built from the same storyboard may differ in layout, style, words, and tooling, yet be functionally equivalent if the audience would leave with the same understanding, feelings, and next actions.

The creator can specify any level of detail, at any granularity of the final artifact. Usually only details that affect reception need to be specified; downstream creators choose the rest. But when the creator has a specific vision for a part of the presentation, that intent is part of the storyboard: it could be a narrative turn, an exact phrase, a font, a diagram, a particular slide, or a finer-grained element. Be as precise as needed, and no more. Treat a specified detail as a requirement, not a suggestion.

The storyboard is the source of truth for both the audience effect and any explicit creative constraints. It need not prescribe how to render unspecified parts.

## Format

One markdown file, usually `storyboard.md`. Beyond the three required items, headings and ordering are free.

```markdown
# <Title>

**Audience:** who they are, what they already know and believe, what they care about. If the real audience is unknown, describe a plausible hypothetical audience member using the least-assuming shared characteristics relevant to the message.
**Outcome:** what they must understand, feel, or do afterward.

## Beats

1. <What the audience should take away at this point.>
2. <Next takeaway.>
```

### Required

- **Audience**: Without this, "effective" has no meaning. If the real audience is unknown, do not pretend to know it or default to an empty "general audience." Construct a hypothetical audience member from the lowest common denominator of what is known about likely recipients: include only characteristics reasonably shared by them and relevant to reception. State assumptions when they matter.
- **Outcome**: The success criterion, stated so it can be checked ("approves the budget", not "is informed").
- **Beats**: An ordered list. Each beat is one thing the audience takes away, written from the audience's point of view ("Sees that churn doubled after the price change"), not as a slide title or topic. Order is binding. Beat count does not dictate slide count.

### Optional (include any level of detail that serves the creator's intent)

Add inline, beside the header, under a beat, or at whatever granularity is useful. A creator may specify broad constraints or precise choices in a particular part of the final artifact. Unspecified details remain for the downstream creator to decide. For example:

- **Duration / setting**: delivery format and time limit (live 10 min, read alone, async video).
- **Evidence**: facts, figures, quotes, or sources that must appear, attached to the beat that needs them. Binding: never altered or invented.
- **Tone**: the intended emotional register, if it matters.
- **Must / must not**: hard constraints (required disclosures, claims to avoid).
- **Emphasis**: which beats carry the weight if time or space is short.
- **Specific creative direction**: a narrative turn, exact wording, visual, diagram, font, layout, or other detail. State where it applies and how exact it is (for example, exact wording versus a preferred phrasing). Follow it at the specified scope; do not generalize it to the whole artifact unless requested.

The storyboard may include any artifact-level detail, including layouts, colors, fonts, images, speaker notes, or animations. Do not prescribe these by default, but do not omit them when they are part of the creator's intent. Distinguish requirements from preferences wherever ambiguity could change the result.

## Writing a storyboard

1. Get the audience and outcome. Infer if reasonable. If the actual audience is unknown, construct and state a plausible hypothetical audience member from the lowest common denominator of likely recipients, using only shared characteristics relevant to the message. Ask only if a missing detail materially changes the intended result.
2. Draft beats backward from the outcome: what must the audience believe at the end, and what must come before that.
3. Cut beats that do not serve the outcome. Merge beats that land as one realization.
4. Attach evidence only where a claim needs support.
5. Include only the level of detail the creator intends to constrain. Leave unspecified details to the downstream creator; preserve every specified detail at its stated scope.

## Interpreting a storyboard

1. Read Audience and Outcome first. Every decision defers to them.
2. Produce the requested artifact (slides, script, document, video outline) with whatever tool is available. Keep beat order and make sure each beat lands for this audience.
3. Use stated evidence exactly. Do not invent facts, figures, or sources; if a beat lacks needed support, flag the gap.
4. Follow all explicit creative direction at its stated scope and precision. Where the storyboard is silent, choose layout, wording, visuals, and slide count freely within stated constraints.
5. Before finishing, confirm each beat lands for the intended or hypothetical audience and that the outcome plausibly follows. Check explicit details too; report any beat or requirement you changed, merged, or could not satisfy.

## Example

```markdown
# Q3 Pricing Change Review

**Audience:** Executive team. Knows the product, has not seen churn data, wary of further price changes.
**Outcome:** Approve rolling back the Enterprise tier price increase.
**Duration:** 10 minutes, live.

## Beats

1. Sees that Enterprise churn doubled in the two months after the increase.
   - Evidence: churn 2.1% → 4.3% (Finance dashboard, Aug–Sep).
2. Believes the price change, not seasonality, is the cause.
   - Evidence: no similar spike in prior two years; churn concentrated in accounts that saw the increase.
3. Understands the rollback costs less than the churn it prevents.
   - Evidence: $180k/quarter lost revenue from rollback vs. $640k/quarter from churn.
4. Feels confident the rollback is low-risk and reversible.
   - Visual: show the rollback steps as a simple three-step diagram. Keep the labels editable; no specific visual style is required.
5. Knows the decision requested today and when it takes effect.
```
