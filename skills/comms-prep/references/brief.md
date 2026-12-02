# Write the communications brief

Write a short brief, working step by step. Answer every item below, or mark it *unknown (and how
it resolves)*: assume X, ask the user, or flag as a gap.

1. **Objective.** What is this for (e.g., explain, convince, surface risk, or get a decision)? What
   should change for the reader if it succeeds? (For technical comms, a useful objective is often:
   *help the reader understand the key points well enough to surface genuine confusion, objections,
   and risks.*) Name the deliverable: e.g., chat reply, single document, or document plus short
   handoff. When asked to improve an existing communication, the deliverable is the improved
   communication itself, not just findings about it.
2. **Audience & context.** Who reads it? One reader or several? Friendly or critical? What is their
   attention budget, and what do they expect from this communication?
3. **Knowledge model.** Answer six questions about the reader: what they **need** / **don't need**
   / **want** / **don't want** to know, what they **already know**, and what you **might be falsely
   assuming** they know. The last question is highest-value: assumed context causes "wait, what?"
   and rework. Never skip it, even for a short output.

   **Language and jargon.** Avoid context-specific terms (labels, abbreviations, coined phrases,
   tools, domain jargon) without evidence the reader is comfortable with them. Judge what the
   reader can use and what to rephrase: having used the term themselves is strong evidence; having
   read it recently or it being ordinary knowledge for their role is supporting evidence, not a
   guarantee. Name specific classes of terms (e.g., internal section headings, abbreviations) to
   avoid. If an unfamiliar term helps the objective, define it in the reader's words at first use;
   otherwise avoid it.

   Watch also for familiar, loaded words central to your point (such as "quality", "simple", or
   "being in control") whose meaning readers carry from lived experience rather than a dictionary.
   Where a label could evoke the wrong picture, note what you mean (and what you do **not** mean,
   where a plausible misunderstanding remains), grounded in concrete experience so the reader
   recognises the thing itself rather than projecting their own association.
4. **Source meaning that must be preserved.** Whenever the communication describes, rewrites, or
   summarises source material, identify the relevant evidence sources and list every key point that
   must survive, for example: asks and their order; stated priorities and their order; ordered
   procedures, instructions, and checklists; numerical and factual data; distinctions the source
   draws (who owns what, which system does which job); conflicts, contradictions, and uncertainties
   in the source; explicit exclusions; and the requested scope (so a writing task stays a writing
   task). Keep the source references with this list so `/comms-review` can verify claims and
   recheck preserved meaning after every revision.
5. **Form factor and structure.**

   - **Form factor.** Choose the right form: short message, checklist, multi-section document, or
     multiple documents. Account for all text the reader will see (title, subject line, headings,
     captions, labels, commit messages) and whether any have separate objectives or audiences. If
     communication *about* this communication is needed (surfacing issues, uncertainties, or open
     decisions), plan where it goes. Working notes stay outside the communication and need not
     persist after review unless explicitly requested.
   - **Why and bottom line up front.** Open with the main answer, finding, recommendation, or ask
     and why it matters to the reader, then give supporting explanation and evidence in the order
     they need it. This applies to informational updates too; use another order only when the
     audience or objective calls for it.
   - **Detailed structure.** For a complex, multi-section, or multi-document communication, read
     [Structure plan](structure.md) before drafting prose.

6. **Style and conventions.** Identify which house style conventions, writing skills, and prompt or
   project instructions apply, including any house-style bans on LLM stylistic or punctuation tells
   (such as a ban on em dashes). Find and name them before drafting so the draft follows them and
   review checks against them.

## Check before drafting

Verify every stopping condition before drafting. Revise the brief if any fail:

1. every item is answered or explicitly parked with how it resolves;
2. "might be falsely assuming" is answered (or its absence justified) and names the terms to
   introduce or avoid;
3. the source-meaning list exists whenever there is source material;
4. the decision on whether a full `/comms-review` is justified is written down (with the invocation
   reminder when yes and no review is already active, or a note that review is underway when called
   from an active `/comms-review`);
5. applicable style conventions and skills are named;
6. the brief introduces no information unjustified by the sources;
7. the brief stays separate from everything returned to the reader.
