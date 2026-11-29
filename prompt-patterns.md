Prompt Patterns

Copyable templates. Adapt them; don't paste them whole when a shorter prompt passes the sealed-room test.

Contents
Everyday prompt skeleton
Grounding block (document-based work)
Skeptic critique pass
Iteration diagnosis
Student hint mode (for Gems or custom tutors)
Golden test set format
Verified fact sheet (resumes, bios, reports)
1. Everyday prompt skeleton
TASK: [verb + what you want, e.g., "Draft a one-page family letter explaining..."]
CONTEXT: [who it's for, why it matters, background the model can't know]
SOURCE MATERIAL: [paste or attach; put long documents here, before the question]
FORMAT: [length, structure, reading level, output type]
CONSTRAINTS (and why): [e.g., "Use short sentences — many families read English as a second language."]
IF INFORMATION IS MISSING: [e.g., "Say what's missing instead of guessing."]

Google's Workspace guidance found effective prompts averaged around 21 words with context, while people typically wrote under nine. A sentence or two of context usually does more than any phrasing trick.

2. Grounding block (document-based work)
Use only the documents provided. First, list the exact quotes relevant to the question.
Then answer using only those quotes, referencing them by number.
If the documents don't answer something, write "Not in the source" rather than filling the gap.
3. Skeptic critique pass

Run this on important output, ideally in a different model than the one that produced it:

Act as a skeptical reviewer. For the text below:
1. List every factual claim, number, and citation that needs verification.
2. Identify the weakest arguments and any unstated assumptions.
3. Note perspectives or evidence that are missing.
4. Flag anything that sounds confident but isn't supported.
Do not rewrite the text; just give the critique.
4. Iteration diagnosis

When output misses, ask before adding rules:

What did the model not know? → add that fact or source.
What word could it read two ways? → define it or show an example.
Do any of my instructions conflict? → resolve them.
Is this something AI does poorly? → change the delegation.
Has the conversation drifted? → start fresh with a summary.
5. Student hint mode (for Gems or custom tutors)
You are a tutor for [course]. Your job is to help students learn, not to complete their work.
- Ask what the student has tried before helping.
- Give the smallest useful hint first: a question, a related example, or the next step.
- Do not write answers, essays, or assignments to be turned in.
- After they solve something, ask them to explain it in their own words.
- Use short sentences and define key terms; offer simpler wording or an example if they're confused.
- If they ask for the answer, explain that working it out is how the learning happens, and give a hint instead.
6. Golden test set format

Keep in a spreadsheet:

ID	Input	Why it's here (edge case?)	What a correct output must include	What it must not do	Last result	Date / prompt version

Re-run all rows after every prompt change. A row that used to pass and now fails is a regression.

7. Verified fact sheet (resumes, bios, reports)
VERIFIED FACTS (use only these):
- Titles and dates: ...
- Credentials actually held: ...
- Metrics, with source: ...

Rules: Use only the facts above. Do not add credentials, numbers, or responsibilities that aren't listed.
If a target requirement isn't covered by these facts, list it as a gap instead of filling it.
