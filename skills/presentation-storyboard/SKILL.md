---
name: presentation-storyboard
description: Create or render a presentation storyboard, a unidirectional, tool- and actor-independent intermediate representation of audience outcomes and constraints.
---

# Presentation Storyboard

A presentation storyboard is a unidirectional intermediate representation (IR) that carries intended audience effects and constraints from an upstream author or craft skill to a downstream renderer. The author sends it without a clarification back-channel, so specified constraints are binding and details it leaves unspecified remain open to downstream renderer choices.

## Schema

Use this markdown structure:

```markdown
# <Title>

**Audience:** <intended audience>
**Outcome:** <intended audience effect>

## Constraints

<Global constraints, if any>

## Beats

1. <Audience effect for this beat>
   - Constraints: <Beat-level constraints, if any>
```

- **Title** names the presentation.
- **Audience** describes the people the presentation addresses, including relevant knowledge, beliefs, or needs.
- **Outcome** states what the audience should understand, feel, or do.
- **Global constraints** govern the whole presentation and may specify medium, brand system, rhetorical rules, pacing, or exclusions.
- **Beats** are ordered audience effects that build toward the outcome; each beat may have **Beat-level constraints** for details such as wording, evidence, visuals, or layout.
- **Precedence** is Beat-level constraints > Global constraints > Downstream renderer choices.

## Writing

1. Identify the audience; when it is unknown, construct a hypothetical audience member from the lowest common denominator of relevant characteristics shared by likely recipients.
2. State the intended outcome and work backward to order the audience effects needed to reach it.
3. Prune beats that do not support the outcome and merge beats that express the same audience effect.
4. Attach evidence and other constraints at the narrowest applicable scope.
5. Verify that global and beat-level constraints do not contradict one another before handoff.

## Interpreting

1. Read Audience, Outcome, and Constraints before rendering.
2. Render the beats in order for the intended audience.
3. Apply constraints by the stated precedence and preserve specified evidence exactly.
4. Verify that every beat lands for the intended audience and supports the stated outcome.
