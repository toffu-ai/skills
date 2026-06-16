# Context Rot Cleanup

Use this when results got worse over time, the assistant used to follow instructions correctly but no longer does, prompts that worked before now produce worse results, or the assistant keeps ignoring prior preferences.

The likely cause is not always a weaker model. Often it is accumulated context: stale custom instructions, conflicting memories, an overlong thread, or old corrections that keep influencing new answers.

Do not just retry the same prompt. Diagnose the context first.

## Step 1: Audit custom instructions

Review all custom instructions or profile settings the user has configured.

Flag each item as one of:

* **Contradiction**: two instructions that cannot both be followed.
* **Expired one-off**: dated or campaign-specific instructions that became permanent.
* **Duplicate / superseded**: repeated guidance or older guidance replaced by newer guidance.
* **Misfiled fact**: metrics, IDs, names, or temporary facts stored as standing instructions.
* **Misfiled procedure**: reusable workflows sitting in custom instructions.
* **Keep**: clear, current, and still useful.

Instructions should contain durable preferences only, not temporary facts or full workflows.

## Step 2: Audit memory

Review saved memories, if memory is enabled.

Look for:

* outdated preferences
* old project facts
* stale budgets, dates, or metrics
* contradictions with current instructions
* memories about completed campaigns or abandoned directions

Flag each as keep, rewrite, or delete.

## Step 3: Audit the current thread

If the conversation is long, identify old drafts, abandoned directions, corrections, or decisions that may still be pulling the assistant backward.

Create a clean handoff block with:

* current decisions
* active names, budgets, dates, audiences, constraints
* what changed
* what to ignore
* immediate next step

Then start a fresh conversation and paste that block as the first message.

## Step 4: Extract reusable workflows

If the thread produced a repeatable result, turn it into a reusable prompt, template, or GPT instruction.

Examples:

* report format
* writing style
* campaign launch checklist
* analysis workflow
* content production process

A fresh thread carries current state.
A reusable prompt carries the process.

Do not rely on a 200-message thread to preserve a workflow.

## Step 5: Propose changes before applying

Before changing anything, show a table:

Scope | Item | Verdict | Why | Proposed action

Then show the cleaned replacement instructions.

Only apply changes after explicit approval.

## Pitfalls

“Same prompt, different result” does not mean the model changed. Prompt parity is not context parity.

A good result may have depended on hidden thread context.

Cleaning custom instructions will not fix a bad tool result.

If the audit finds no context rot, say so.
