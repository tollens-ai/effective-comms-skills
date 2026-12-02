---
name: comms-prep
description: >-
  Prepare a communications brief defining objective, audience, knowledge model, and preserved
  source meaning immediately before drafting human-facing findings, explanations, recommendations,
  decision requests, or text intended for publication or reuse (e.g., READMEs, public PR messages,
  tutorials, documentation, error messages, reports, or website copy). Finish underlying work first
  (e.g., fix the bug before preparing the explanation). Generally reuse an adequate existing brief
  while the conversation and objective stay the same; run retroactively when a draft exists without
  an adequate brief.
---

# Comms Prep: prepare before drafting

A communication succeeds when it fits its audience, meets their needs, and achieves a clear
objective. This brief defines the objective, audience and context, knowledge model, evidence
sources and preserved source meaning, and (when needed) structure plan, guiding both drafting and
any `/comms-review` that follows.

**Be liberal with it: whenever you are writing for people, consider `/comms-prep`.**

## 1. Decide whether to reuse or prepare

**Adequacy.** A brief is adequate when its answers for objective, audience and context, knowledge
model, source meaning, form factor and structure, and style conventions are accurate and complete
for the communication.

**Reuse.** Generally reuse an adequate brief while the conversation and objective stay the same,
including across replies in a back-and-forth exchange. Amend it if something changes and it is no
longer adequate.

**Scale and quick path.** Scale the brief to the artifact. For a small artifact it may be four
lines answered in seconds: who reads this and when · what you know that they don't · what they
must understand · what would mislead them.

For a routine, low-stakes reply, answer those four questions directly, draft (or check the draft),
and self-review for objective, reader understanding, and source meaning. Neither a written brief
nor `/comms-review` is required on this path. A reply is low-stakes when a misunderstanding would
be cheap to correct in the next exchange: the same test of objective, audience, and cost of
failure used below to decide whether full review is justified. Shortness alone does not make a
message low-stakes: a short message that reaches a wide audience, fixes a decision, or will be
reused is not on this path. Continue below for substantive or consequential communications.

**Authoring boundary.** Generally run this skill once the substance is worked out and immediately
before drafting. If the requested work is itself writing, that boundary is the start of drafting.
If underlying work must happen first, finish that work before preparing; foreseeing that a report
will follow does not move the boundary to task start.

**Retroactive use.** If a draft already exists without an adequate brief, prepare the brief from
the draft's intended purpose rather than copying assumptions from its text. Return the brief and
draft to the caller: if `/comms-review` is active, resume the calling phase with its round count
intact; otherwise let the router or author act on the review decision once.

**Where it lives.** The brief is an artifact, not a thought: keep it in scratch space outside the
returned workspace, in context, or as a brief chat summary when appropriate, available alongside
the draft for `/comms-review`. If you have no writable scratch space outside the returned
workspace, hold the brief in context rather than creating note files inside the workspace you will
return. Keep it outside the reader-facing communication and never include it in workspace files
delivered to the audience.

## 2. Write the communications brief

Read [Write the communications brief](references/brief.md) when creating or materially amending a
brief. It holds the six items to answer (objective, audience and context, knowledge model, source
meaning to preserve, form factor and structure, style and conventions), the pointer to the
structure plan for multi-section and long documents, and the pre-drafting check.

### Decide whether to run `/comms-review`

Decide whether the communication justifies running `/comms-review` (content checks plus an
independent audience-review loop) once drafted. Weigh the objective, audience, and cost of failure:
a few review rounds usually cost less than repeated back-and-forth with a confused reader, and
almost certainly cost less than misleading a wide audience.

Record the decision in the brief. If `/comms-review` is already active (from Phase 1 retroactive
prep or a brief refresh after a second FAIL), record that review is underway and return to the
calling phase with its round count intact rather than scheduling another review. Otherwise, if full
review is justified, end the brief with a note instructing the drafting agent to invoke
`/comms-review` when the draft is complete.

## 3. Unresolved questions

If a question arises during prep that you cannot answer:

- Ask the user when you can get a reply this turn.
- Otherwise, note the gap in the brief and escalate if it materially affects communication quality.
- When neither you nor the user knows (for example, information an absent author did not provide),
  use your best judgement together and document the ambiguity.

Never overstate certainty or invent facts. If part of the communication is not possible, say so
plainly and deliver the unaffected remaining parts.

## 4. Writing the communication

Draft from the brief, following every style convention and skill it names. Say what you mean as
plainly and precisely as serves the objective: choose words whose sense and grammatical use match
what you mean, use established idioms only in their established sense, make clear what each
modifier refers to as the reader reads it, and avoid mannered prose. Use metaphors or analogies
only when they clarify the point for the reader and accurately map the relationship they rely on.

Words themselves carry no feelings: when the experience behind a point matters to the objective,
give concrete details the reader can recognise. Where a central loaded or experiential word (such
as "quality" or "being in control") could otherwise be taken in a materially different sense by
this reader, ground it in concrete experience and state what you do **not** mean as well as what
you mean. Use contrasts ("X, not Y") only when the negated side changes what the reader
understands or does (for example, clearing up a plausible misconception or stating an explicit
exclusion); cut decorative negations added only for cadence.
