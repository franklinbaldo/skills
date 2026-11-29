---
name: llm-work-via-subagents
description: >-
  Use authorized in-session subagents instead of a scripted hosted LLM loop
  for bulk labeling, extraction, review, summarization, or independent model
  judgments. Use when the harness supports delegation and the assignment
  permits it. Not for one-off calls or unattended, large scheduled workloads.
---

# Do LLM work by spawning subagents, not by scripting an API

> **Scope:** this skill is about fanning out **in-harness subagents within the current session** — synchronous orchestration you supervise. For delegating coding tasks to **external, async Jules sessions** (multi-repo work that keeps running after your session ends), use the `verne-orchestration` skill instead.

## The default

Use this workflow only if the harness permits delegation for the current task. Otherwise work in
manageable inline batches. Do not substitute a hosted API or transfer data
without authorization. For **many items** or **several distinct roles**, the instinct to "write a script that calls the
Anthropic (or any) API with a key, looping over the items" is almost always the wrong tool.
Spawn subagents instead.

Why subagents win:

- **No API key, no plumbing.** The script approach reinvents auth, rate-limit handling,
  retries/backoff, cost accounting, and error recovery — all of which subagents give you
  for free.
- **Parallel by construction.** N subagents run concurrently; a script loop is serial
  unless you also build concurrency.
- **Natural orchestration.** You stay the orchestrator: dispatch work, collect structured
  results, merge. No separate process to babysit.
- **It's what the agent harness is for.** Reaching for a raw API call from inside an agent
  that already spawns agents is working against the grain.

## The two shapes

**1. Shard a bulk task across parallel subagents.** Split the items into batches; spawn one
subagent per batch with the same brief; collect and merge. Use for: labeling/annotating a
corpus, classifying or tagging many records, extracting fields from many documents,
summarizing many items, processing many messages/emails/transcripts.

**2. One subagent per role (ensembles / multi-perspective).** When you want several
*different* takes on the same input — an evaluator ensemble, multi-rater review, a
panel of personas — spawn one subagent per role, each with its **own brief**, in parallel.
Differentiated briefs make their outputs (and errors) decorrelate, which is the whole point
of an ensemble. Use for: judging/verifying labels, bulk QA, red-team vs. defend, scoring
against multiple rubrics.

In both shapes the subagents return **structured output** (JSON, tagged spans, verdicts)
and the orchestrator does the merge/validation. Subagents should not need shared mutable
state; give each a self-contained brief and let it return its piece.

## The one real exception

Write a script with a programmatic API call when the job is **unattended, very-large
batch** at a scale where spawning is impractical — tens of thousands of items, scheduled
CI runs, or pipelines that must be reproducible without an agent in the loop. There, a
scripted call (often to a cheaper/smaller model) is the right tool. For interactive work,
hundreds-to-low-thousands of items, and anything needing judgment or an ensemble,
prefer authorized subagents when the work can be split cleanly.

## What this looks like

- "Label these 2,000 documents with categories X/Y/Z" → shard into batches, one labeling
  subagent per batch, merge. NOT a `for doc in docs: client.messages.create(...)` script.
- "Have a strict reviewer, a blind re-labeler, and an adversarial checker verify this gold
  set" → three subagents, three briefs, in parallel. NOT one script with three prompts.
- "Summarize each of these 300 transcripts into a newsletter blurb" → shard across
  subagents. NOT an API loop.
- "Translate this one paragraph" → just do it inline; not a batch, no subagents needed.
- "Re-tag this 40k-row dataset nightly in CI" → scripted batch call (the exception).

## Real-use postmortem

After material use, assess routing, outcome, quality delta, concrete instruction effect, and any friction/workaround. Routine success stays ephemeral. If there is actionable learning, search `franklinbaldo/skills` issues and update a matching issue or open a sanitized **Skill use feedback** issue. Never publish secrets or private/confidential data merely to report feedback.
