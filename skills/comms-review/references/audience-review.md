# Phase 3: Audience review

First, check whether subagents or delegated agents are available by inspecting your tool surface or
attempting to launch a fresh reviewer. If the capability is absent or the attempt fails, run a
written self-review as the degraded fallback: drop the author frame, read line by line from the
brief's audience perspective, and write the findings down. A same-frame skim does not count. This
is less effective than independent review, but better than nothing.

Use a **fresh** agent for each round, with no memory of earlier rounds. Include **only** these five
inputs in its prompt:

1. the target reader and their situation, including attention budget;
2. what the reader knows, limited to the terms the brief's knowledge model accepted (the brief
   already weighed reader usage, task context, and role knowledge; do not add unaccepted terms);
3. the objective;
4. the complete delivery as the reader will see it, including the chat handoff;
5. the question and answer format below.

Never send the rubric, the brief, working notes, or unevidenced knowledge claims.

The reviewer answers one question (**does this audience, knowing only the evidenced knowledge,
succeed at the objective?**) and FAILS on any of: left confused, lost, or frustrated · unclear
what a term or number refers to · unclear why something is relevant · unclear what to do or
conclude · any ambiguity that blocks understanding or action (including unclear modifiers). It ends
its response with reviewer-authored text in this exact form:

```text
Verdict: <PASS or FAIL>
Blocking findings: <none, or a concise list>
```

Take exactly one branch:

- **PASS.** Finalize per the skill's *After Phase 3: finalize* section.
- **First FAIL.** Fold the findings through Phase 2 ([Content checks](content-checks.md)), redo the
  source-meaning check, and run a **new** round. When a finding raises a question the sources do
  not answer, first check whether tightening the draft's scope or stating the boundary plainly
  resolves it without inventing facts; do not stop after a first FAIL for nice-to-have details
  outside the task's scope.
- **Second FAIL.** Reassess why review is not converging. If the findings show the brief was wrong
  about the reader or objective, rerun `/comms-prep` folding in everything found so far. Fix issues
  within your authority, revise, and allow **one final round**. Failing twice does not itself
  create a need for approval: ask only when a fix genuinely requires information or a decision you
  do not own, bringing a concrete proposal to the person who can supply it. **Who decides:**
  content, scope, and facts → the requestor/reader; the rubric or this process → the standard's
  owner. Wait only for that required input; if it is unavailable or the final round still fails,
  deliver as partial.

A partial delivery is the last reviewed version plus one plain statement of the unresolved limit in
the handoff (in plain reader-facing words, without private review prompts, rubric IDs, or internal
verdict text). That statement is the only text added after review.
