# Setup for razor-token

Read this file only when `razor-token.md` next to `SKILL.md` is missing or incomplete, or when the user asks to change the settings. If `razor-token.md` already has the answers, do not ask again.

## How to ask

- Ask all six questions together, so the user answers once. Do not ask them one by one over six turns.
- Use clickable options if the tool has them. Otherwise list numbered options the user can answer with numbers.
- Ask for free text only when the user picks "Other" and an example is needed.
- Before asking, check which models the current tool can actually use, and list them. The best model and the cheapest model are both chosen from that list. Do not offer only "the newest model in this environment" or "the cheapest model in this environment". If no list can be found, say so and ask the user to name the models.
- Save the answers next to this skill in `razor-token.md`. Stay within that range afterwards. If the skill folder is read-only, ask the user where to save the file, or keep the answers in the tool's memory if it has one.

## The six questions

1. **Which kinds of work do you mainly do?** Allow more than one. Options:
   - Software development: code, debugging, repositories
   - Data analysis and statistics: cleaning, statistics, charts
   - Research and academic writing: manuscripts, figures, literature
   - Literature search and information gathering: search, extraction, classification
   - Office documents: reports, spreadsheets, slides
   - Translation and language editing
   - Teaching and training materials: lessons, courses, exercises
   - Product and design: requirements, specs, prototypes
   - Business writing: email, proposals, marketing and operations copy
   - Other
2. **Which model should be the best one?** Options are the available models found above.
3. **Which is the cheapest model that is still acceptable?** Options are the same available models.
4. **What should the default usage level be?** Usage means how much reasoning and output the model spends, not speed. Options:
   - Low: least usage, for simple or repeated work
   - Medium (default)
   - High: more usage, for hard work
   The six questions are asked together. If the user does not allow high, or any higher level, and still picks High as the default, save the default usage as Medium.
5. **May high, or any higher level, be used?** Default: no.
6. **Turn on efficiency (finishing faster) as well?** Default: off. Read and use `efficiency.md` only if the user turns it on.

Do not put the agent questions below into these six, and do not make users who leave efficiency off skip past them.

## Follow-ups, only after the six are answered

- If question 1 includes "Other", ask for one typical task in that kind of work. See whether it is similar to one of the kinds above. If not, use the example to decide how to split the work and which model level to use. If "Other" was not picked, do not ask for this example.
- If question 6 turns efficiency on, then ask these agent questions, also with clickable or numbered options:
  1. To go faster, may work be split across several agents in parallel?
  2. What kind of model should the parallel agents use? Options are the available models, plus "Other". If "Other" is picked, ask for an example of the kind of model the parallel agents should use.
  3. Should the number of parts depend on the task, rather than being fixed? Default: yes, the task decides.
- If efficiency stays off, do not ask the agent questions.

## Example `razor-token.md`

```markdown
# razor-token

- Work: research and academic writing
- Best model: <model name>
- Cheapest acceptable model: <model name>
- Default usage: medium
- high: not allowed
- Efficiency: off
```

Later, when a kind of task is finished with a certain model, add a line such as `- Literature extraction: <model name>`.

## Examples by kind of work

Use these only to guide judgment. They do not set a fixed number of parts.

- Research and academic writing: three unrelated figure edits can be split; use the better model at medium usage for figures. A literature search can run separately on the cheap model. A one-sentence wording change is done directly, not split.
- Software development: locating an error and fixing one piece of code is done directly. Split only when searching for information and editing unrelated modules happen together. When reading code, search first, then read near the matches.
- Information gathering: search and extraction use the cheap model. The final synthesis and judgment use the better model. Do not reread whole sources that were already extracted.
- Office documents: editing one spreadsheet is done directly. Writing a report, editing a spreadsheet, and making slides can be split if the three do not depend on each other.
- Data analysis: if cleaning and charting depend on each other, do them in order yourself. Two unrelated analyses can be split; simple summaries use the cheap model.
- Translation: translating one short passage is done directly. Translating several independent documents can be split; terminology checks and final review use the better model.
- Teaching and training materials: editing one lesson or one exercise is done directly. Several independent lessons or exercise sets can be split. Final review of accuracy and level uses the better model.
- Product and design: editing one requirement or one screen note is done directly. Unrelated specs, copy, and prototypes can be split. Decisions about scope and tradeoffs use the better model.
- Business writing: editing one email is done directly. Several independent emails, proposals, or pieces of copy can be split. Final review of claims and tone uses the better model.
