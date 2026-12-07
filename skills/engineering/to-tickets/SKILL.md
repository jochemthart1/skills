---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker). Use when the user wants tickets or issues made from a plan, or when a grilling session has reached a shared understanding that should become work.
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in under 150k tokens of a fresh context window, counting reading the code, implementing, and running its related tests. The user clears context between tickets, so a ticket can rely on nothing but its own text and the code
- Any prefactoring should be done first

</vertical-slice-rules>

**Numbering and the full-tests ticket.** One ticket of work stays a single ticket: it runs the full test suite and commits. Two or more tickets of work get a final **full-tests ticket** that carries no work:

- Title every ticket with a `(n/N)` suffix, where N counts the full-tests ticket: `Granary rework (1/3)`, `Granary rework (2/3)`, `Granary rework: full tests (3/3)`.
- Each work ticket runs only its **related tests**: the tests it writes or changes, plus the existing tests covering the code it touches, per test kind (unit, integration, end-to-end): never a full suite, even where the project docs say to run one at the end of every issue. Its acceptance criteria say "Related tests pass".
- The full-tests ticket is blocked by every work ticket. Its acceptance criteria say "Full test suite passes", followed by the steps of the "Batch end" section in the project's `CLAUDE.md` / agent docs (when there is one), copied in as criteria so the ticket stands on its own. It fixes any failures itself; when a fix won't fit in its budget, it creates a new ticket for that fix, records the failure, and stops without committing.
- A single ticket of work gets no suffix, and its criteria say "Full test suite passes".
- Every ticket ends in its own commit.

**On-request Batch end.** When the project's agent docs say the Batch end runs only at the user's request, the full suites are the user's to start: add the full-tests ticket only when the user asked for one in this session, and give every ticket, a lone one included, "Related tests pass".

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**The direct-change ticket.** The **direct changes** a grilling session collected (glossary terms, ADRs, `CLAUDE.md` or docs lines, data values) all go into **one** work ticket of the batch, usually small. It blocks only the tickets that need its result.

**Parallel-safe.** Mark every ticket `Parallel-safe: yes` or `Parallel-safe: no`, judged by the parallel-safe rule in the project's `CLAUDE.md` / agent docs; `/implement-batch` runs parallel-safe tickets side by side. With no rule found, every ticket is `no`. Judge the direct-change ticket by what it touches: under a typical rule, docs only is `yes`, a data file the tests read is `no`.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name, with its `(n/N)` suffix
- **Blocked by**: which other tickets (if any) must complete first
- **Parallel-safe**: yes or no
- **What it delivers**: the end-to-end behaviour this ticket makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish the tickets to the configured tracker

Publish the approved tickets. **How** depends on the tracker `/setup-matt-pocock-skills` configured; the tickets are the same either way, only the shape of the blocking edges changes:

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below: one ticket per file, never a single combined file.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. Create no parent issue: the `(n/N)` titles and blocking chain group the tickets. If the source was an existing issue, make each ticket its sub-issue (tracker doc's operation). Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Parallel-safe:** yes / no, with the reason in a few words.

**Status:** ready-for-agent

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2
- [ ] Related tests pass (or, on the full-tests ticket or a lone ticket: Full test suite passes)

</local-ticket-template>

<issue-template>

## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

**Parallel-safe:** yes / no, with the reason in a few words.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Related tests pass (or, on the full-tests ticket or a lone ticket: Full test suite passes)

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

</issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
