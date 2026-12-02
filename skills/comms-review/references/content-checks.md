# Phase 2: Review against the rubric

Run **every** check below. For each, look for concrete instances in the draft. If it has no
applicable subject in the draft, or satisfying it would contradict the communication objective or
factual information, say so in your notes and move on. If a check finds issues, revise inline if
it is within your authority and knowledge. Don't make things up just to fix issues or change the
meaning; it's better to leave the draft as it is and note and escalate an issue. If you revise the
communication, apply the checks again. Note two things as you go: changes you made, and issues
you could not resolve.

**Every part of the communication is under review.** Its title, subject line, headings, bylines,
captions, diagrams, visuals, annotations, link text, any metadata the reader sees, and the exact
chat handoff that will accompany it are held to every check below just as the main body is. If the
title is bad, the audience might not even read the rest. Inspect any rendered diagrams or images
directly and check that they match the prose's current claims and level of abstraction rather than
showing stale or vague detail. When a delivery spans multiple files or includes attached examples,
check them together so companion files do not contradict each other or quietly undercut a claim in
the main piece.

### Source meaning

Go through the brief's list of source meaning that must be preserved. Confirm each item is in
the draft or visibly dispositioned. There's no point having a communication that reads well if an
ask was dropped, a priority reordered, a distinction lost, a contradiction silently resolved, an
exclusion ignored, or the scope changed! *Redo this check after every substantive revision* to
avoid errors creeping in.

**Trustworthy:** *can the reader believe every claim?*

| # | Check | Catches |
|---|---|---|
| C14 | **True against the referent (the source being described).** Every factual claim about a source (what it is, contains, counts, says) comes from inspecting that source now, not from memory or plan. Anything the reader could falsify by opening a source is checked. | Counts that do not match; a PR described from its intent rather than its diff. |
| C7 | **Uncertainty is legible.** Findings, assumptions, guesses, and open decisions are distinguished, and each sits where it limits a claim. | Uncertainty hidden, overstated, or piled at the end. |

**In the reader's language:** *can they understand it without stopping?*

| # | Check | Catches |
|---|---|---|
| C1 | **Names before coordinates.** Every section, item, ticket, path, or ID is named in plain words before or beside its coordinate. | "Item 2 fails here.", "According to C-1A" |
| C12 | **Use only terms the reader can use without friction; introduce the rest properly.** Every term is one we are confident the reader uses, or it is defined in their terms at first use. New terms that help are welcome once introduced. | A worker's jargon passed through as if shared; a term the reader must stop and decode; an acronym or term that means something else in the reader's field (such as "RAG" for red/amber/green to AI readers). |
| C16 | **Direct statement.** Say things plainly. Metaphors and idioms are welcome when they make the point clearer for the reader, not as decorative filler that makes the reader work to recover a simple idea. | "A dial worth turning" for "a parameter worth varying"; decorative phrasing that shows off the writer instead of clarifying the point. |
| C17 | **Precise words, modifiers, and analogies.** Words mean what you intend and fit the sentence cleanly. Modifiers clearly attach to the right thing. Central words that readers could picture differently (such as "fast", "simple", or "autonomous") are grounded in concrete examples or observable behavior, with a plain "not X" only if a plausible misunderstanding remains. Any metaphor or analogy makes a comparison that genuinely holds up on the point being made. | Near-synonyms or logical connectors that subtly say the wrong thing (for example, "refute" for "deny", or "except" where no exception exists); modifiers that attach to the wrong noun; ungrounded loaded words like "seamless" or "autonomous" left for the reader to guess; hand-wavy analogies that break down as soon as you think about them. |

**The right content:** *is this what this reader needs, and nothing else?*

| # | Check | Catches |
|---|---|---|
| C2 | **No hidden author context.** Nothing relies on context only an author had: working notes, earlier drafts, prior conversation. | "As discussed" with no discussion in view. |
| C3 | **No retained rejected ideas.** Rejected ideas are absent unless documenting provenance is part of the objective. | Options kept with rejection notes. |
| C4 | **No process-history leakage.** Process history is absent unless it is important to the objective or audience. Provenance is stated as a fact about the thing ("verified against the repo"), not the author's activity. | Tool narration, retries, "I went and checked.", "This does not contain (irrelevant thing)" |
| C5 | **Purpose/audience fit.** Content fits the objective and reader. | Stream of consciousness writing, text for the convenience of the author. |
| C8 | **Why and bottom line up front.** The opening gives the main answer, finding, recommendation, or ask and why it matters to the reader, including in informational updates. Supporting explanation and evidence follow in the order the reader needs them, unless the audience or objective calls for another order. | Details before the point; relevance left for the reader to infer. |
| C15 | **Every clause is necessary.** Brevity comes from cutting what does not change understanding or action, including empty "X, not Y" contrasts and defensive justifications arguing against objections nobody raised. Keep a contrast or disclaimer only when it clears up a real misunderstanding or states an explicit exclusion. | The same point in intro, body, and summary; decorative sentences irrelevant to the objective; empty "X, not Y" filler or unprompted defences ("none doing another's work"); vacuous modifiers that state the obvious ("a good factory" when nobody wants a bad one). |

**Shaped for consumption:** *does the form serve how they will actually read it?*

| # | Check | Catches |
|---|---|---|
| C6 | **Recommendation not buried.** The recommendation and next action are explicit and easy to find. | Reader must derive "so what?" |
| C9 | **One list, one kind.** Each list holds one kind of thing; mixed kinds are split into typed groups. | Decisions, FYIs, and defects in one list. |
| C10 | **Form matches consumption.** Structure and density match consumption: summary before detail, typed lists for parallel content, one idea per block or bullet. | A paragraph encoding a table. |
| C11 | **References are typed.** Each reference is declared required reading with a working link, or stands as supplemental with nothing depending on it. | A required "see X" the reader cannot open. |
| C13 | **Visible framing is part of the artifact.** Titles, headings, captions, and labels describe the artifact's effect for the reader, not the author's task. | A precise body under a task-shaped title. |
