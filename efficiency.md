# Efficiency

This part is off by default. Use it only if the user turned efficiency on during setup, or later asks for faster work.

Goal: finish the task faster without lowering quality. Efficiency means the time to finish the whole task, including waiting and redoing work.

When efficiency conflicts with saving tokens, first make sure the work is done right once, then see which side gains more. Do not pull large amounts of source text into the main conversation to go faster.

## Settle first what decides the later steps

- At the start, find the decision that determines the later steps, such as which meaning a requirement has, what the data format is, or which approach to take. Settle it before expanding the rest of the work.
- For a large change, or one that is easy to get wrong, write a few lines on the plan and what counts as done before starting.
- If the direction is wrong, no amount of later speed avoids redoing the work.

## Fewer turns

- If it can be done in one go, do not split it into several turns.
- Send independent lookups, reads, and commands together in the same turn.
- Make several edits to the same file at once.

## Parallel work

- Run work in parallel only when the parts do not depend on each other and running them together shortens the wait.
- Do dependent steps in order, not in parallel.
- Parallel subagents each have their own context, which increases total tokens. When running in parallel only to save time, make sure the saved waiting is worth the extra tokens.
- While subagents run, the main conversation keeps doing work that does not overlap with them, instead of stopping to wait again and again.
- Use a subagent's result once it returns. Do not redo the work yourself before it returns.

## Reuse

- Use existing results, extracts, scripts, and indexes directly. Do not regenerate them.
- Give repeated multi-step operations to a script, instead of redoing them step by step each time.
- Run long commands in the background and check the result when they finish. Do not check progress turn after turn in the conversation.

## Efficiency must not cost context

- Do not pull large amounts of source text into the main conversation for efficiency.
- Give fast, broad searches to a script or a subagent. The main conversation takes back only conclusions and paths.
- Do not skip key checks to go faster. Redoing work costs both time and tokens.
