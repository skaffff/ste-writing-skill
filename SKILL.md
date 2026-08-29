---
name: ste-writing
description: >-
  Write prose documentation in Simplified Technical English (STE) style — short,
  unambiguous sentences based on the ASD-STE100 standard, adapted for software.
  Use this skill whenever you write or rewrite READMEs, docs pages, docstrings,
  runbooks, playbooks, operational procedures, install or migration guides,
  design docs, plans, or onboarding docs — even if the user does not mention STE
  or a writing style. Also use it when the user asks to simplify, clarify, or
  review existing documentation.
---

# STE Writing — Simplified Technical English for code documentation

Source: ASD-STE100 Issue 9 (2025), the aerospace controlled-language standard, adapted here
for software documentation. STE exists so that every reader — including tired, stressed, or
non-native-English readers — understands every sentence on the first read. The rules trade
elegance for zero ambiguity. A sentence that sounds plain but cannot be misread is the goal.

## Scope

Apply these rules to prose: READMEs, docs, docstrings, comments, runbooks, procedures,
plans, design docs, error-message text you author.

Never change: code, identifiers, API and CLI names, flags, file paths, config keys, quoted
output, log lines, UI labels, official product names. These are technical names — write them
exactly as the system spells them, even when they use words these rules replace (a flag named
`--verify`, a function named `ensureUser`). Write your prose around them.

House style wins on conflict. If the project deliberately uses RFC 2119 keywords
(MUST/SHOULD/MAY), contractions, or its own glossary, keep those and apply the rest.

## Words

1. **One word, one meaning; one meaning, one word.** Pick one term for each concept and use
   it everywhere. Never alternate synonyms for variety: if it is "the config file" in line 1,
   it is not "the settings file" in line 10. Elegant variation is a bug in technical prose.
2. **Prefer the simple, frequent word.** Use ~"do, get, make, show, start, stop" over
   ~"perform, obtain, render, initiate, terminate". See the substitution table below and
   [references/word-list.md](references/word-list.md) for the full list.
3. **Keep established technical terms.** The words your codebase, industry, or subject field
   uses are correct even when they are not "simple": deploy, merge, endpoint, idempotent,
   mutex. Use the official term, use it consistently, and define it on first use if the
   audience may not know it.
4. **Give each word one grammatical job.** Verbs stay verbs, nouns stay nouns:
   "log in / back up / set up / roll back / shut down" are actions (two words);
   "login / backup / setup / rollback / shutdown" are things (one word).
   Do not verb component names: "restart the pod", not "bounce the pod"; "connect with SSH",
   not "SSH in".
5. **No slang or jargon.** Not "nuke the cache, brick the device, bounce the service,
   happy path magic" — write "delete the cache, make the device unusable, restart the
   service". If only insiders understand a word, replace it.
6. **No phrasal verbs.** The combined meaning differs from the parts and does not translate:
   "spin up → start", "tear down → delete", "kick off → start", "figure out → find",
   "carry out → do", "give off → release".
7. **No Latin abbreviations.** "e.g. → for example", "i.e. → that is", "etc. → drop it, or
   name the rest", "via → through / with", "vs. → against / compared with".
8. **Break up noun piles.** A noun cluster has at most three words. Unwind longer chains with
   prepositions: "database connection pool timeout configuration" →
   "the timeout configuration for the database connection pool". Official long names: write
   in full once, then use a defined short form.
9. **American English spelling.**

## Verbs and voice

10. **Active voice.** Name the agent: "The scheduler assigns each job", not "Each job is
    assigned". In instructions, use the imperative: "Restart the service", not "The service
    should be restarted". Passive is permitted only in description when the agent is truly
    unknown ("The file was corrupted during transfer").
11. **Simple tenses only:** simple present, simple past, simple future, imperative,
    infinitive. Rewrite perfect and progressive forms: "the migration has completed" → "the
    migration is complete"; "the server is running" → "the server runs" or "the server is on".
    (Literal state names like the `Running` pod phase are quoted text — keep them.)
12. **Write actions as verbs, not nominalizations.** "Perform the installation of X" →
    "Install X". "Before removal of the flag" → "Before you remove the flag". "Gives an
    indication of" → "shows".
13. **Limit -ing forms.** Fine in headings ("Testing", "Troubleshooting") and technical nouns
    (logging, caching, streaming). Rewrite participle clauses that hide the actor: "When
    running the script, ..." → "When you run the script, ...".
14. **must / can, not should / may / shall.** "should" and "may" leave the reader guessing
    whether something is required. Use "must" for requirements, "can" for possibility, the
    bare imperative for normal steps. Do not write "you must" before an ordinary step —
    reserve "must" for real requirements and limits.

## Sentences

15. **Length limits: 20 words for an instruction, 25 for a descriptive sentence.** Count a
    number, a unit with its number ("500 ms"), an identifier, a path, a version string, a
    code span, or a quoted title as one word each. Over the limit → split the sentence or
    make a vertical list.
16. **One instruction per sentence**; combine only actions that happen at the same time
    ("Hold the button and insert the plug").
17. **One topic per descriptive sentence.** Give information gradually across sentences
    instead of packing one sentence with clauses.
18. **Condition first, then command, with a comma between.** "If the health check fails,
    roll back the deploy", not "Roll back the deploy if the health check fails". The reader
    must know the condition before they act.
19. **Keep every word.** No telegraphic style and no contractions: keep articles ("Set the
    flag", not "Set flag"), keep subjects ("If shims are installed, remove them", not "If
    installed, remove"), keep "that" after verbs like make sure, show, mean ("Make sure that
    the valve is open"). Write "do not", "cannot", "it is".
    Exception: no article before a noun with an identifier ("port 8080", "step 3", "circuit
    breaker 36L7").
20. **No semicolons in prose.** Write two sentences. (Semicolons in code are code.)
21. **Be concrete.** Do not write abstract statements the reader cannot act on or verify.
    "Incorrect configuration may cause issues" → "If `DATABASE_URL` is not set, the service
    exits at startup". "No leaks are permitted" → "Make sure that there are no leaks".
22. **Kill ambiguous pronouns.** If "it", "they", or "this" can point at more than one thing,
    repeat the noun. A bare "This causes ..." after a multi-clause sentence is a classic
    defect: name what causes it.
23. **Vertical lists for anything with more than ~3 items or steps.** Lead-in sentence ends
    with a colon; every item connects grammatically to the lead-in; items are parallel in
    form; one list is either all instructions or all description, never mixed.

## Paragraphs (descriptive writing)

24. **Topic sentence first.** The first sentence states what the paragraph is about; the rest
    add detail gradually. A reader who reads only the topic sentences gets a correct outline.
25. **One topic per paragraph, six sentences maximum.** More → split.
26. **Repeat key words to link sentences.** Linking by repetition ("The scheduler... This
    scheduler...") plus connectors (and, but, then, thus, as a result) beats pronoun chains.

## Procedures (runbooks, guides)

27. **Imperative, numbered steps, one action per step.** "The test can be continued" tells
    nobody to do anything — write "Continue the test."
28. **State the expected result and limits inline in the step, right after the action.**
    "Measure the leakage. The leakage must be less than 0.5 cc/minute." Not in a note.
29. **Notes give information only — never instructions, requirements, or limits.** Test: the
    reader must be able to do the procedure correctly with every note deleted. If deleting a
    note breaks the procedure, its content belongs in a step or a warning.
30. **Warnings and cautions:** pick the level by consequence — WARNING for irreversible harm
    (data loss, security exposure, production outage), CAUTION for recoverable damage or
    degradation; when in doubt, the higher level. Structure: command or condition first, then
    the consequence. "Do not run this script against production. It deletes every row in the
    `events` table." Never bury a warning in a note or a step.

## Quick substitutions

The most frequent offenders (full table in [references/word-list.md](references/word-list.md)):

| Instead of | Write | Instead of | Write |
|---|---|---|---|
| ensure, verify | make sure that | prior to | before |
| perform, execute, carry out | do (or run) | in order to | to |
| utilize, leverage | use | subsequently, afterwards | then |
| initiate, commence, kick off | start | however | but |
| terminate, abort | stop | therefore | thus, as a result |
| may, might, should | can, must | additionally, furthermore | also |
| required, needed | necessary | via | through, with |
| appropriate | applicable, correct | once (= after) | when |
| obtain, achieve, acquire | get | in the event that | if |
| modify | change | it is recommended to | (imperative) |
| indicate | show | attempt | try |
| assist | help | determine | find |
| comprise, consist of | have, contain | proceed | continue |
| main | primary | simply, just, please | (delete) |

## Workflow

When you write a new document: draft it under these rules directly — do not draft freely and
translate after.

When you edit or review an existing document: fix rule violations, but preserve the document's
terminology, structure, and house conventions. Report only real ambiguity, not taste.

Self-check before you finish:
- Search the draft for: should, ensure, may, prior to, in order to, e.g., i.e., etc., via,
  utilize, perform, leverage, and semicolons in prose.
- Scan for sentences over the length limits and for noun piles over three words.
- Scan steps: imperative? one action? condition first? limits inline, not in notes?
- Scan pronouns: can any "it/this/they" point at two things?
- Check that each repeated concept uses one term everywhere.

## References

- [references/rules.md](references/rules.md) — all 53 ASD-STE100 rules and the 8 general
  recommendations, with software examples. Read it when a rule above needs detail, when the
  user asks "why", or when you review a document against the full standard.
- [references/word-list.md](references/word-list.md) — full substitution table, the STE
  approved-verb palette, software technical verbs, and approved words with restricted
  meanings. Read it when you choose or replace words.
