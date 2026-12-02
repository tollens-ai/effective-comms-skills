# Phase 2: Review against the rubric

Run **every** check below against concrete instances in the draft. If a check has no applicable
subject, or satisfying it would contradict the objective or factual accuracy, note why and move
on. Revise issues inline when they are within your authority and knowledge. Never invent facts or
distort meaning to clear a check: leave supported meaning intact, note the unresolved issue, and
escalate if a material fix requires a fact or decision you do not own. Recheck after revising.
Record two lists in your working notes: changes made and unresolved issues.

**Every reader-visible piece is under review.** Title, subject line, headings, bylines, captions,
annotations, link text, visible metadata, and the exact chat handoff are held to every check below,
just like the main body. A bad title can stop the audience from reading the rest.

### Source meaning

Check every item on the brief's preserved-source-meaning list and confirm it is in the draft or
visibly dispositioned. Fluent prose fails if an ask was dropped, a priority reordered, a
distinction lost, a contradiction silently resolved, an exclusion ignored, or the scope changed.
*Redo this check after every substantive revision.*

**Trustworthy:** *can the reader believe every claim?*

| # | Check | Catches |
|---|---|---|
| C14 | **True against the source being described.** Every factual claim about a source (what it is, contains, counts, or says) comes from inspecting that source now, not from memory or a plan. Anything the reader could falsify by opening the source is verified. | Counts that do not match; a PR described from its intent rather than its diff. |
| C7 | **Uncertainty is legible.** Findings, assumptions, guesses, and open decisions are distinguished, and each sits where it limits a claim. | Uncertainty hidden, overstated, or piled at the end. |

**In the reader's language:** *can they understand it without stopping?*

| # | Check | Catches |
|---|---|---|
| C1 | **Names before coordinates.** Every section, item, ticket, path, or ID is named in plain words before or beside its coordinate. | "Item 2 fails here."; "According to C-1A." |
| C12 | **Reader-usable terms.** Every term is one the brief's evidence shows the reader can use without friction, or is defined in their terms at first use. Helpful new terms are welcome once introduced. | Internal jargon passed through as if shared; an unfamiliar term the reader must stop to decode. |
| C16 | **Direct statement.** Prefer plain, direct phrasing over mannered prose or decorative figurative filler. Metaphors and idioms are welcome when they clarify the point for the reader; cut figurative phrasing that merely decorates a simple statement or makes the reader work to recover it. | "A dial worth turning" for "a parameter worth varying"; "earns its keep" for "still matters"; flourish that displays the writer and obscures a plain point. |
| C17 | **Precise word meanings, referents, and analogies.** Every word's chosen sense and grammatical use express the intended meaning (judging established idioms and clichés in their established sense); where a central loaded or experiential word could be taken by this reader in a materially different sense, it is grounded in concrete experience (including what is *not* meant where helpful); every modifier makes clear what it refers to at the moment the reader reads it; and any metaphor or analogy accurately maps the relationship it relies on. | Near-synonym, category, or grammatical-use slips ("quality" for "indications of quality"; calling "move fast and break things" a single quality "priority" rather than a "prioritisation" where speed outranks avoiding breakage; "users can authentication" for "users can authenticate"); a central loaded word like "quality" or "being in control" left ungrounded where this reader will project a materially different meaning; modifiers whose referent is unclear when read ("closed report" when the reader cannot tell what is closed: the report itself or the items it covers); hand-wavy metaphors or analogies whose mapped relationship does not hold. |

**The right content:** *is this what this reader needs, and nothing else?*

| # | Check | Catches |
|---|---|---|
| C2 | **No hidden author context.** Nothing relies on context only an author had: working notes, earlier drafts, or prior conversation. | "As discussed" with no discussion in view. |
| C3 | **No retained rejected ideas.** Rejected ideas are absent unless documenting provenance is part of the objective. | Options kept with rejection notes. |
| C4 | **No process-history leakage.** Process history is absent unless it matters to the objective or audience. State provenance as a fact about the thing ("verified against the repo"), not the author's activity. | Tool narration, retries, "I went and checked.", "This does not contain (irrelevant thing)." |
| C5 | **Purpose and audience fit.** Content fits the objective and reader. | Stream-of-consciousness writing; text organized for the author's convenience. |
| C8 | **Why and bottom line up front.** Open with the main answer, finding, recommendation, or ask and why it matters to the reader, including in informational updates. Supporting explanation and evidence follow in the order the reader needs them, unless the audience or objective calls for another order. | Details before the point; relevance left for the reader to infer. |
| C15 | **Every clause is necessary.** Brevity comes from cutting what does not change understanding or action, including empty contrast clauses added only for cadence. Keep contrasts ("X, not Y") when the negated side changes what the reader understands or does (for example, clearing up a plausible misconception or stating an explicit exclusion); cut decorative negations whose removal changes nothing for the reader. | The same point repeated in intro, body, and summary; decorative sentences irrelevant to the objective; empty contrast clauses ("define the next era, not patch the old one" when removing the negation changes nothing for the reader, as distinct from a real clarification like "bounded stress, not command-and-control" or an explicit exclusion like "new accounts, not renewals"). |

**Shaped for consumption:** *does the form serve how they will actually read it?*

| # | Check | Catches |
|---|---|---|
| C6 | **Recommendation not buried.** The recommendation and next action are explicit and easy to find. | Reader must derive "so what?" |
| C9 | **One list, one kind.** Each list holds one kind of thing; split mixed kinds into typed groups. | Decisions, FYIs, and defects in one list. |
| C10 | **Form matches consumption.** Structure and density match consumption: summary before detail, typed lists for parallel content, one idea per block or bullet. | A paragraph encoding a table. |
| C11 | **References are typed.** Each reference is declared required reading with a working link, or stands as supplemental with nothing depending on it. | A required "see X" the reader cannot open. |
| C13 | **Visible framing is part of the artifact.** Titles, headings, captions, and labels describe the artifact's effect for the reader, not the author's task. | A precise body under a task-shaped title. |
