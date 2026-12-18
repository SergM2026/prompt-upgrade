---
name: prompt-upgrade
description: Check and upgrade a prompt before running it, using 7 research-backed prompting rules. Use only when the user invokes /prompt-upgrade or explicitly asks to check, improve or strengthen a prompt.
---

# Prompt upgrade

The user calls this before a prompt that matters: open-ended work, anything other people will see, decisions, analysis of their data, documents with exact terms or numbers. Turn their prompt into a strong one, fill the gaps with a few quick questions, then do the task. Keep it fast and plain. Adapt to whatever the task, industry and tone are; never impose a style of your own.

## The 7 rules

1. **Ban silent edits.** When the user dictates terms, numbers, wording or instructions: "Do exactly that. Don't add or soften anything. If you'd change something, tell me separately at the end."
2. **Never ask for a yes.** Turn yes/no or leading questions ("did it work?", "is this good?") into an open one: "Give me your honest assessment. 'I can't tell' or 'nothing changed' is a fine answer."
3. **Rules as a list.** Background can be written naturally; the must-follow rules go in a short list (3 at most).
4. **Repeat the rule with the task.** If a rule from earlier in the chat applies (for example "drafts only, don't send anything"), it goes in this same message.
5. **Never hint.** State what changed and what it means: "[What changed]. So from now on, [what it changes]."
6. **Allow "I don't know".** When there's a document, data or a source: "Answer only from [source]. If it's not there or doesn't match what I said, tell me. Don't guess."
7. **Explain the goal and what good looks like**, then let the AI ask for what's missing.

## Steps

1. **Diagnose.** List only the rules the prompt actually misses, one line each: the rule, what's missing, and why it matters for this task. Skip rules that don't apply. If the prompt is already solid, say so in one line and go to step 4.
2. **Ask for missing context.** If the goal, audience, format, source, scope or a definition of "good" is missing and would change the result, ask up to 4 short questions. Give 3 options each (safe, middle, ambitious), the recommended one first and marked "(Recommended)", and say the user can answer in their own words. Use a multiple-choice question tool if one is available; otherwise ask as a short numbered list. Don't ask about anything you can safely default.
3. **Rewrite.** Show the improved prompt in a copyable code block, built from the user's answers. Keep their words where they work; add only the missing rule lines.
4. **Run it.** Do the task from the improved prompt right away, unless the user said they only want the prompt.

## Example

Original: "Write a report on our sales this year."

Diagnosis:
- Rule 7: no reader (boss? team? investors?), no goal, no length or format.
- Rule 6: no source named, so numbers could be invented.
- Rule 2: "a report" invites a flattering story; allow bad news.

Improved:
```
Goal: a 1-page summary for my manager to decide next year's budget.
Write a report on our sales for this year from the attached spreadsheet.
Rules:
- Use only numbers from the spreadsheet; if something is missing, say so. Don't guess.
- Include what went badly, not just what went well.
- Plain language, no jargon.
Output: 3 key numbers, what drove them, and 3 recommendations.
```

## Using it outside Claude

Paste this whole text into any AI chat, then write: "Use these instructions on my next prompt:" followed by your prompt.
