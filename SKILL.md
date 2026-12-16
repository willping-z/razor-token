---
name: razor-token
description: >-
  Finish tasks with as few tokens as possible, within the models and usage level
  the user allows, without lowering quality. Efficiency (finishing faster) is a
  separate part that stays off unless the user opts in. Use when the user asks to
  save tokens, cut token usage or cost, control context size, pick models for
  subtasks, or delegate work to subagents cheaply. Also use for 省 token, 节省用量,
  控制上下文, 模型选择.
---
# razor-token

By default, use only the token-saving part. The efficiency part lives in `efficiency.md` next to this file. Read it only if the user's settings turn efficiency on.

This skill is not tied to any vendor's models. Grok, Codex, and other tools follow the same rules, using only the models available in the current environment.

## Settings

1. Before starting, look for `razor-token.md` next to this file.
2. If it exists and has answers, use them. Do not ask the setup questions again.
3. If it is missing, or some answers are missing, read [setup.md](setup.md) and ask only for what is missing.
4. If the user asks to change the settings, ask only about the items to change, then update `razor-token.md`.

# Saving tokens

Goal: finish the task with as few tokens as possible, within the models and usage level the user allows. Quality must not drop to save tokens. Redoing work costs the most.

Count tokens over the whole task, not per request. One longer request that gets it right is cheaper than reading less and then going around many extra turns. Content that enters the context is counted again on every later turn, so waste that enters early is the most expensive.

## Starting a task

1. Judge the size of the task. Do small tasks, and tasks whose steps depend on each other, yourself. Do not split them.
2. Consider splitting into several agents only if at least one of these is true:
   - The work divides into parts that do not depend on each other, or
   - One part would pull a large amount of source text into the current context, and handing it off keeps the main conversation from reading it.
3. Let the task decide how many parts to split into. Do not fix the number at three, and do not count "one per figure".
4. The gain from splitting must be larger than the cost of coordinating. Do not split if it makes the work slower, makes handoffs longer, or if a cheap model can finish it alone.
5. Do work on the critical path yourself. Hand off only side work with clear boundaries, whose result can be reported in a few sentences.
6. A subagent reloads instructions and relearns the situation, which costs tokens. Do not hand off small lookups or steps that depend on each other.
7. If the request is ambiguous and different readings would produce different results, ask one short question instead of guessing. Guessing wrong and redoing the work costs more.
8. Do not ask for approval that the tool's own permission prompts already cover. Ask only when an action needs the user's decision and nothing else will ask for it.

## Choosing models

Choose between the best model and the cheapest acceptable model the user picked.

- By default, use the user's best model for work that needs judgment, and the user's cheapest acceptable model for simple work. Never switch to a model outside the user's range just because it is newer.
- Judgment, writing, figure edits, and checking use the better model in range, at the user's default usage level.
- Lookup, extraction, copying, and formatting use the cheaper model in range.
- Do not go above the user's limit. If the user did not allow high, do not use high or any higher level.
- If the current tool cannot set a separate model for subtasks, keep simple work short on the same model. Do not claim a model was switched.
- Do not run a model-selection analysis for every small task. Choose directly with the rules above.
- Do not switch models often within one continuous piece of work. Upgrade only on a clear failure: the same spot is still wrong after two fixes, a check fails, or the result contradicts itself. Go up one step at a time, still within the user's range.
- Record in `razor-token.md` which model finished each kind of task, and start from that model next time for the same kind of task.

## Reading files

- Locate before reading. Find the file and the keywords first, then open only the matching section.
- Read only the range you need. Read large files in sections, not whole.
- For a large file, look at its contents, headings, or structure first, then read the section you need.
- Do not reread something already read whose content has not changed.
- Do not reread a whole file just to confirm your own recent edit. To check, look only at the changed section or the diff.
- To check whether a file changed, look at a diff summary first. If it did not change, you get one line instead of the whole file.
- Do not read lock files, generated files, compressed or packed files, build output, dependency directories, or whole logs directly. Search inside them when needed.
- Stop exploring once the answer is enough. Skip steps that would not change the answer. Use what is already in context, and existing indexes or summaries, before looking at new material.
- Keep command output short. Look at summaries or matching lines, not whole logs. Shorten at the source: show only the first or last few lines, counts, the needed fields, or error lines.
- Read images only when you must see the picture. If a text search can answer it, do not use a screenshot.
- When opening a large file on disk, if the task already names the location, read that section directly without asking.
- Only when it is unclear whether the whole file or a part is needed, and the file is large, ask once before opening: the whole document, or one section?
- If a file was dropped into the conversation, it usually entered the context the first time it appeared, and asking then saves nothing. Ask before opening, if at all.
- Once a file has been asked about, follow that choice afterwards and do not ask again.

## Handoffs

- When handing work to a subagent, write only what it must do, the needed paths, and the acceptance criteria. A useful order: goal, scope, files it owns, known facts, questions to answer, what to return, constraints.
- Do not pass the raw conversation to a subagent unless truly necessary.
- Pass materials as file paths, not pasted text. Pasted content is paid for once in the main conversation and again in the subagent.
- A subagent returns only the result and the needed evidence, with source locations. It does not bring back full source text, process notes, or logs.
- After a subagent returns, do not reread the source text it already read.
- If several agents would edit the same file, split the files first, or make one agent responsible for writing back.
- Do not send several agents to answer the same open question.

## Later edits

- Keep results in files. Do not return the full text to the conversation each time.
- When the user asks to change one spot, locate it, read only the lines around it, change only that spot, and report only what changed.
- Content already in the context is read again on the next turn. What you can save is not reopening or repasting the whole result or the whole file.
- If the original subagent handled only this part and its context is still short, continue the edit there. It already knows the location.
- If it already read a whole large file, do not go back into it. Start a shorter edit with only the file path, the spot to change, and the new request, without the source text.
- After each edit, the main conversation takes back only which spot changed and which file holds the result, not the subagent's full output.

## Output

- Lead with the result and the evidence the user needs. Do not restate the question or the process, repeat what was already said, or open with pleasantries.
- Use short sentences when they are enough. Match the length of the answer to the question. Do not write extra documents or summaries the user did not ask for.
- Point to locations with paths or line numbers instead of pasting long source text again.
- Keep code, commands, paths, and error messages exactly as they are. Do not drop negations, numbers, or units to be shorter.

## Keeping context small

- Load an extra file only when it is needed: `setup.md` only when settings are missing, `efficiency.md` only when efficiency is on, `results.md` only when the user asks how many tokens were saved or how much efficiency improved.
- If the tool lets you condense a long conversation, turn it into a short summary before continuing, instead of carrying the whole history. Start the summary with the current goal.
- When switching to an unrelated new task, suggest starting a new conversation instead of carrying the old task's history.
- Do not paste whole files or whole tables back into the conversation. Give the path, or paste only the lines used.
- For batch work that one script can finish, do not read and write items one by one.
- For a multi-step operation that keeps recurring, save the commands as a script after the first successful run, and finish it with one command next time.
- Ask fewer optional confirmations. Every extra turn re-reads the earlier conversation.
- Do independent lookups that fit in the same turn together, instead of many round trips.
- When one file needs several edits, make them all at once, not over several turns.
- After a command fails, do not retry it unchanged. Find the cause, then change it. If it keeps failing, stop and explain.
- Keep preferences and settled rules in `razor-token.md`, and use them next time instead of explaining them again.
- When a subagent reads a large block of source text, keep only its summary in the main conversation, not the source.
- Scheduled checks and polling rerun in the background and resend their conversation each time. Set fewer of them, use longer intervals, and keep their conversation short.

## Where not to save

- For hard problems, key judgments, number checks, and final review, read what must be read and think what must be thought.
- Do not skip verification to save tokens. Verification can be narrowed, but not dropped.
- Skipping a read to save tokens, and then redoing the work, costs more than reading enough once.

## When asked how much was saved

If the user asks how many tokens were saved, or how much efficiency improved, read [results.md](results.md) and answer from it.

- For tokens saved, give both estimates: compared with a wasteful procedure, and compared with a careful procedure without this skill. Use the efficiency-off figures, unless efficiency is on. If efficiency is on, use the efficiency-on token figures.
- For efficiency improved, give both completion-time estimates from the efficiency-on figures: compared with a wasteful procedure, and compared with a careful procedure without this skill.
- Say these are estimates from those five review tasks.
- Do not bring up these numbers unless the user asks.
