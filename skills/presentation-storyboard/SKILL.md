---
name: presentation-storyboard
description: Write or interpret a tool-independent presentation storyboard, a markdown file that specifies what an audience should understand, feel, and do, beat by beat, so any presentation tool or workflow can produce equivalent presentations. Use when asked to plan, define, storyboard, or outline a presentation or talk, or when given a storyboard file to turn into slides, a deck, a document, or a script.
---

# Presentation Storyboard

A storyboard defines a presentation by its **effect on the audience**, not by its appearance or wording. Two presentations built from the same storyboard may differ in layout, style, words, and tooling. They are equivalent if the audience would leave with the same understanding, the same feelings, and the same next actions.

Therefore a storyboard states what must be *received*. It does not state how to render it. If something would not change how the audience receives the presentation, leave it out.

## Format

One markdown file, usually `storyboard.md`. Beyond the three required items, headings and ordering are free.

```markdown
# <Title>

**Audience:** who they are, what they already know and believe, what they care about.
**Outcome:** what they must understand, feel, or do afterward.

## Beats

1. <What the audience should take away at this point.>
2. <Next takeaway.>
```

### Required

- **Audience**: Without this, "effective" has no meaning.
- **Outcome**: The success criterion, stated so it can be checked ("approves the budget", not "is informed").
- **Beats**: An ordered list. Each beat is one thing the audience takes away, written from the audience's point of view ("Sees that churn doubled after the price change"), not as a slide title or topic. Order is binding. Beat count does not dictate slide count.

### Optional (add only when it changes reception)

Add inline, beside the header or under a beat, and only if it is a real constraint:

- **Duration / setting**: delivery format and time limit (live 10 min, read alone, async video).
- **Evidence**: facts, figures, quotes, or sources that must appear, attached to the beat that needs them. Binding: never altered or invented.
- **Tone**: the intended emotional register, if it matters.
- **Must / must not**: hard constraints (required disclosures, claims to avoid).
- **Emphasis**: which beats carry the weight if time or space is short.

Do not add sections for layouts, colors, fonts, images, speaker notes, or animations. If the audience's reception truly depends on a visual, state it as an effect ("the audience must see before and after side by side"), not a design instruction.

## Writing a storyboard

1. Get the audience and outcome. Infer if reasonable; otherwise ask.
2. Draft beats backward from the outcome: what must the audience believe at the end, and what must come before that.
3. Cut beats that do not serve the outcome. Merge beats that land as one realization.
4. Attach evidence only where a claim needs support.
5. Check the file contains nothing about tooling or visuals that could change without altering reception.

## Interpreting a storyboard

1. Read Audience and Outcome first. Every decision defers to them.
2. Produce the requested artifact (slides, script, document, video outline) with whatever tool is available. Keep beat order and make sure each beat lands for this audience.
3. Use stated evidence exactly. Do not invent facts, figures, or sources; if a beat lacks needed support, flag the gap.
4. Choose layout, wording, visuals, and slide count freely within stated constraints.
5. Before finishing, for each beat, confirm where the audience receives it and that the outcome plausibly follows. Report any beat you changed, merged, or could not satisfy.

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
5. Knows the decision requested today and when it takes effect.
```
