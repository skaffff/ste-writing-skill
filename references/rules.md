# ASD-STE100 Issue 9 — the writing rules, distilled for software documentation

This file condenses Part 1 of ASD-STE100 Issue 9 (January 2025): 53 rules in 9 sections,
plus 8 general recommendations. Each rule keeps its original number so you can trace it back
to the standard. "Adaptation" notes translate aerospace concepts to software documentation.
Examples marked "avoid → write" are software examples in the spirit of the standard's own.

STE divides all technical text into two kinds, with different rules:

- **Procedural writing** — tells the reader to do something (runbooks, install guides,
  migration steps, how-tos). Imperative mood, 20-word sentence limit.
- **Descriptive writing** — tells the reader how something is or works (architecture docs,
  READMEs, design docs, reference prose). No imperatives, 25-word sentence limit.

Two supporting concepts from the standard:

- **Technical noun** — a domain term for a thing, approved by your company, industry, or
  subject field. In software: component, service, API, file, flag, product, and protocol
  names, plus established terms of art (endpoint, mutex, container).
- **Technical verb** — a domain term for an action. STE explicitly approves a computer
  category: click, enter, press, type, copy, paste, delete, drag, enable, disable, encrypt,
  save, scroll, sort, boot, debug, download, format, install, load, reboot, update, upgrade,
  upload, and similar. Industry-standard software verbs (run, build, deploy, merge, commit,
  push, clone, configure, restart) qualify under the same principle (rule 1.8).

---

## Section 1 — Words

**1.1 — Use only: words from the approved dictionary, technical nouns, technical verbs.**
The STE dictionary approves ~875 general words — the most frequent words of technical
English. Everything else is either a domain term (allowed) or gets replaced.
*Adaptation:* you cannot carry the dictionary, so apply the intent: prefer simple, frequent
general words; allow real domain terms; replace fancy general words (see word-list.md).

**1.2 — Use each approved word only as its approved part of speech.**
In STE, "test" is a noun, never a verb ("do a test"); "damage" is a noun ("cause damage to");
"help" is a verb ("with the aid of", not "with the help of").
*Adaptation:* give each word one grammatical job and keep it. The high-value software case is
verb/noun pairs: log in (v) / login (n), back up (v) / backup (n), set up (v) / setup (n),
roll back (v) / rollback (n), shut down (v) / shutdown (n), check out (v) / checkout (n).
- avoid: "Login to the server and setup the agent."
- write: "Log in to the server and set up the agent."

**1.3 — Use approved words only with their approved meaning.**
One word carries one meaning in the whole document. STE example: "follow" means only "come
after" — for instructions, write "obey".
*Adaptation:* if "job" means a Kubernetes Job in one paragraph, do not use "job" loosely for
"task" in the next. Reserve loaded words for their technical meaning.

**1.4 — Use only the approved forms of verbs and adjectives.**
Verbs exist in a fixed set of forms (see 3.2); adjectives in base, -er, -est forms.

**1.5 — You can use words that fit a technical noun category.**
STE lists 22 categories of legitimate technical nouns (parts, tools, materials, systems,
numbers and units, quoted text, roles and organizations, documents, computing terms, and so
on). Category 19 explicitly covers computer science and IT: backup, database, firewall,
interface, metadata, operating system, plug-in, token, update, and similar.
*Adaptation:* your domain vocabulary is legal. Prose around it follows the rules.

**1.6 — A word that is not approved is usable only when it is (part of) a technical noun.**
STE example: "main" must become "primary" in prose, but "main landing gear" stays because
that is the part's name.
*Adaptation:* never rewrite official names. The branch is `main`; the flag is `--verify`;
the method is `ensureUser()`. Write around them: "run `git checkout main`", and in prose
still prefer "the primary branch" over "the main branch" only if the project itself does not
say "main branch" — established project wording wins (1.8).

**1.7 — Do not use technical nouns as verbs.**
STE: "Oil the surfaces" → "Apply oil to the surfaces".
*Adaptation:* do not verb names and things: "SSH into the box" → "connect to the host with
SSH"; "Grafana the metric" → "add the metric to a Grafana dashboard"; "curl the endpoint" →
"send a request to the endpoint with `curl`" (or show the command).

**1.8 — Use the technical nouns that your company, industry, or subject field approves.**
*Adaptation:* the codebase's glossary is the authority. If the code says "worker", the docs
say "worker" — not "agent", "runner", or "executor". If AWS says "Availability Zone", so do
you.

**1.9 — When you must invent a technical noun, make it short (max three words) and easy to
understand.**

**1.10 — No regional, slang, or jargon words as technical nouns.**
The standard's own examples are from IT: do not write "brick the router". If only a small
group understands the word, it fails.
*Adaptation:* "nuke the cache" → "delete the cache"; "bounce the service" → "restart the
service"; "the box" → "the host"; "prod is wedged" → "production does not respond".

**1.11 — Do not use different technical nouns for the same item.**
STE example: one procedure called the same part "servo control unit", "actuator", and
"control unit" — the fix is one name, everywhere.
*Adaptation:* the most common defect in software docs. Pick "config file" or "settings file",
never both.

**1.12 — You can use verbs that fit a technical verb category.**
Categories: manufacturing processes; **computer processes and applications** (input: click,
enter, press, swipe, tap, type; UI/application: clear, close, copy, cut, delete, deselect,
disable, drag, enable, encrypt, erase, filter, highlight, maximize, minimize, navigate, open,
paste, save, scroll, sort, store, validate, zoom in, zoom out; system: abort, boot,
communicate, debug, download, format, install, load, manage, process, reboot, update,
upgrade, upload); subject-field verbs; legal verbs.
Two constraints: use a plain approved verb when it is enough ("if you find broken wires",
not "if you detect broken wires" — but "the scanner detects metal" is correct because
detection is what the system does); and use the precise verb, not a vague one.

**1.13 — Do not use technical verbs as nouns.**
STE: "Give the hole a ream" → "Ream the hole".
*Adaptation:* "do a deploy" → "deploy"; "perform a restore" → "restore"; "after the install
completes" → "after the installation completes" or "after you install X". Past participles as
adjectives are fine: "the reamed hole", "the deployed revision", "the merged branch".

**1.14 — American English spelling** (unless an official directive says otherwise).
color, behavior, initialize, canceled, artifact.

---

## Section 2 — Multi-word nouns

**2.1 — Multi-word nouns: three words maximum.**
Long noun clusters hide which word modifies which, and readers whose languages put the head
noun first parse them worst. Unwind with prepositions (of, on, in, for, that).
- avoid: "runway light connection resistance calibration" (5 words)
- write: "calibration of the resistance of the runway light connection"
- avoid: "database connection pool timeout configuration value"
- write: "the value that configures the timeout of the database connection pool"

**2.2 — A technical noun longer than three words: write it in full first, then shorten.**
Two methods:
1. Full name once, then a defined short form or official abbreviation: "the ramp service
   door safety connector pin (referred to below as the safety connector pin)". Introduce
   abbreviations in parentheses at first use: "Main Fuel Metering Unit (MFMU)".
2. Hyphenate the words that act as one unit, to group correctly:
   "main-gear-door retraction-winch handle".
Do not abbreviate short names (three words or fewer) — a procedure full of abbreviations is
harder to read, not easier. Never alter an official name that already contains hyphens.
*Adaptation:* "the horizontal pod autoscaler (HPA)" once, then "the HPA". Do not write "the
DB conn pool cfg".

---

## Section 3 — Verbs

**3.1 — Use only the verb forms in the dictionary.**

**3.2 — Allowed verb forms and tenses:** infinitive, imperative, simple present, simple past,
simple future, and past participle **as an adjective**. Not allowed: present/past perfect
("has adjusted", "had adjusted"), progressive ("is adjusting"), and other complex
constructions.
- avoid: "The operator has adjusted the linkage." → write: "The operator adjusted the
  linkage."
- avoid: "The migration has been completed." → write: "The migration is complete."
- avoid: "The daemon is listening on port 80." → write: "The daemon listens on port 80."

**3.3 — Use the past participle only as an adjective** — before a noun, or after be, become,
stay. "Examine the disassembled unit." / "The unit is disassembled." That is a condition, not
passive voice.

**3.4 — No auxiliary + participle constructions.** They create forbidden tenses and passive
voice.
- "The seat is to be installed before the cushion." → "Install the seat before the cushion."
- "The volume can be adjusted." → "You can adjust the volume." (descriptive) or "Adjust the
  volume." (procedural)
- "The value must be set." → "Set the value."
- "The sleeve will be adjusted by the robot." → "The robot will adjust the sleeve."

**3.5 — Use the -ing form only as (part of) a technical noun.**
-ing words shift between verb, adjective, and noun, which breeds ambiguity and run-on
sentences. Allowed: headings and titles ("Testing", "Troubleshooting"), technical nouns
(logging, caching, routing, streaming, servicing), and functional modifiers (the switching
relay, a polling loop). The dictionary itself approves only a handful of -ing words
(during, opening, remaining, missing, and a few more).
- avoid: "When running the script, make sure you are using the correct profile."
- write: "When you run the script, make sure that you use the correct profile."
- avoid: "Failing to set this flag results in the job silently exiting."
- write: "If you do not set this flag, the job stops and does not report an error."

**3.6 — Active voice. Passive only in descriptive writing, and only when the agent is
unknown.**
Four repair methods:
1. Promote the "by" agent to subject: "The circuits are connected by a relay." → "A relay
   connects the circuits."
2. Find the real action verb: "These values are used by the computer to calculate X." →
   "The computer calculates X from these values."
3. In procedures, use the imperative: "The test can be continued." → "Continue the test."
4. No agent stated? Use "you" (the reader) or "we" (the project/company): "The valve can be
   opened manually." → "You can open the valve manually."
Genuinely unknown agent is the one legal passive: "During transmission, the data was
corrupted."

**3.7 — Describe an action with a verb, not a noun.**
- "The ohmmeter gives an indication of 450 ohms." → "The ohmmeter shows 450 ohms."
- "Before the removal of the unit ..." → "Before you remove the unit ..."
- "performs validation of the input" → "validates the input"

---

## Section 4 — Sentences (rules common to both kinds of writing)

**4.1 — Write short and clear sentences.**
Procedures: short direct commands. Description: one topic per sentence, information given
gradually. Never abstract:
- avoid: "No leaks are permitted." → write: "Make sure that there are no leaks."
- avoid: "Different temperatures will change the cure time." (how?)
- write: "When the temperature increases, the cure time decreases." — better yet, give the
  numbers.
- avoid: "Misconfiguration may lead to unexpected behavior."
- write: "If `retries` is 0, the client fails on the first network error."

**4.2 — Do not omit words or use contractions to shorten sentences.**
Omitted subjects, verbs, and articles create ambiguity; contractions hide "not".
- "Can be a maximum of five inches long." → "Cracks can have a maximum length of five
  inches."
- "Rotary switch to INPUT." → "Set the rotary switch to INPUT."
- "If installed, remove the shims." → "If shims are installed, remove them."
- "Remove the bolt and stop." (a part called "stop"? or halt?) → "Remove the bolt and the
  stop."
- "don't" → "do not".
*Adaptation:* the telegraphic README style ("Requires Node 20. Supports linux/amd64 only.")
fails this rule: "This tool requires Node 20. It supports only linux/amd64."

**4.3 — Use a vertical list for complex text.**
Mechanics: lead-in sentence ends with a colon; each item starts with a capital letter; each
item connects grammatically and logically to the lead-in; full-sentence items end with a
period, fragment items do not; the last item ends with a period; no commas or semicolons at
item ends; keep nesting shallow and item form parallel. One list is either all instructions
or all description — never both. In safety lists, repeat the negative per item ("DO NOT X.
/ DO NOT Y."), not once above.

**4.4 — Use connecting words and phrases to link related sentences.**
Approved connectors include: and, but, then, thus, as a result, at the same time. Also
demonstrative adjectives: "Tag the disassembled parts. This method helps you during
assembly."

**4.5 — Use articles (the, a, an) and demonstrative adjectives (this, these) before nouns.**
Do not drop them to save space: "Turn the shaft assembly", not "Turn shaft assembly".
No article in general statements ("Solvents can cause damage to paint") and none before a
noun followed by an identifier ("Tag circuit breaker 36L7"; "on port 8080"; "in step 3").
In a series, article placement carries meaning: "the new O-rings, spacers, and nut" (all
new) versus "the new O-rings, the spacers, and the nut" (only the O-rings are new).

---

## Section 5 — Procedural writing (runbooks, how-tos, migration guides)

**5.1 — Maximum 20 words per sentence.** Applies to warnings and cautions too. Notes get 25.
Split long instructions; if two actions are simultaneous and cannot be split into steps,
write two sentences inside one step.

**5.2 — One instruction per sentence** — unless the actions occur at the same time.
- "Set the TEST switch to the middle position and release the SHORT-CIRCUIT TEST switch."
  → two numbered steps (sequential actions).
- Legal combined forms: "Hold the panel open and install the fastener." "Remove and discard
  the seal."
A step may hold two sentences when the second is the immediate result or limit of the first:
"Measure the leakage. The leakage must be less than 0.5 cc/minute."

**5.3 — Write instructions in the imperative.**
"Continue the test.", not "The test can be continued." — the reader must know it is their
job, now. Do not add "you must" to ordinary steps; reserve "must" for safety-critical
requirements and limits.

**5.4 — Condition first, then command, separated by a comma.**
"When the light comes on, set the switch to NORMAL." The reader must meet the condition
before acting — put it where they read it first. Watch comma placement; it changes meaning:
"If the drive does not operate correctly, disconnect it." vs "If the drive does not operate,
correctly disconnect it."
*Adaptation:* "If the canary reports errors, roll back the release." — never the reverse
order.

**5.5 — Notes give information only — never instructions.**
A note must not contain commands, requirements, limits, tolerances, or results. Limits go
inline in the step, immediately after the action. Anything needed to prevent damage or harm
is a caution or warning, not a note.
The deletion test: read the procedure with all notes removed. If it still works completely,
the notes are correct. If not, move the missing content into a step.
- Correct note: "NOTE: The gyroscope becomes stable after approximately 15 seconds."
- Wrong note: "NOTE: Make sure that the ventilation system operates." → that is a step.
- Wrong note: "NOTE: Do not bend the lines too much, or damage can occur." → that is a
  CAUTION.

---

## Section 6 — Descriptive writing (architecture docs, READMEs, design docs)

**6.1 — Give information gradually.** One subject per sentence. If a sentence needs a second
read, it holds too much.

**6.2 — Use key words and key phrases to give the text a logical structure.**
Link sentences by repeating the key terms, and by connectors (and, but, then, thus, as a
result). Never vary terminology mid-text — the repetition is the structure:
"The scheduler assigns each job to a worker. The scheduler reads the queue every second.
If the queue is empty, the scheduler sleeps."

**6.3 — Maximum 25 words per descriptive sentence.**

**6.4 — Use paragraphs to group related information.** Each paragraph starts with a topic
sentence; the following sentences explain it or add detail. A reader who collects only the
topic sentences gets a faithful outline of the document.

**6.5 — One topic per paragraph.** The topic sentence carries the new information and links
it (via a key word or connector) to what came before.

**6.6 — Maximum six sentences per paragraph.** Longer → split by sub-topic.

---

## Section 7 — Safety instructions (admonitions, warnings, callouts)

Definitions in the standard: a **warning** = risk of injury or death; a **caution** = risk of
damage to objects; a **note** = information only.
*Adaptation for software:*
- **WARNING** — irreversible or severe consequence: data loss, security exposure, production
  outage, money charged.
- **CAUTION** — recoverable damage or degradation: state that needs manual cleanup,
  performance collapse, noisy alerts.
- **NOTE** — information only, never an instruction (rule 5.5).
Both risks at once → use the higher level.

**7.1 — Use the applicable word (WARNING/CAUTION) to identify the level of risk.**
Do an honest risk analysis first. The standard's example upgrades a vague caution about
oxygen-tube cleanliness to a warning, because oxygen plus grease explodes.

**7.2 — Start a safety instruction with a clear and accurate command or condition.**
"DO NOT ...", "ALWAYS ...", or "WHEN you do X, ..." — not a vague statement of importance.
- avoid: "CAUTION: EXTREME CLEANLINESS OF OXYGEN TUBES IS IMPERATIVE."
- write: "WARNING: MAKE SURE THAT THE OXYGEN TUBES ARE FULLY CLEAN. OXYGEN AND GREASE MAKE
  AN EXPLOSIVE MIXTURE."

**7.3 — Give the risk or consequence.**
The reader who understands the specific risk is careful; the reader who sees "be careful"
is not.
- "WARNING: Do not run `cleanup.sh` against production. It deletes every row in the `events`
  table, and there is no undo."

Formatting (uppercase, symbols, admonition syntax) is the house style's business; the
content rules above are STE's.

---

## Section 8 — Punctuation and word count

**8.1 — All standard punctuation except the semicolon.** The semicolon invites long
sentences and is easy to misuse. Write two sentences. (Colons before lists are required;
semicolons inside code are code.)

**8.2 — Hyphens connect words that act as one unit:** compound modifiers before a noun
(high-pressure chamber, quick-release fastener, read-only replica), two-word numbers
(forty-seven), letter/number shapes (L-shaped bracket, O-ring, 3-prong connector), compound
verbs (heat-treat, short-circuit, jump-start), and prefix collisions (pre-engage, de-icing,
re-encrypt).

**8.3 — Parentheses are for:** references ("(refer to Figure 1)", "(see step 3)"), item
identifiers ("the bolts (68)"), step numbering, abbreviations at first use ("(HPA)"),
singular-and-plural at once ("the test(s)"), short explanations ("(the ON legend is off)"),
and alternatives ("open the left (right) panel").

**8.4 — In a vertical list, the colon ends the sentence for word count.** The lead-in obeys
the 20/25-word limit by itself; each item counts as its own sentence with its own limit.

**8.5 — Text in parentheses counts as one word** of the host sentence, and separately as its
own sentence.

**8.6 — Count as one word each:** numbers; a number with its unit ("500 ms"); abbreviations
(HPA, a.m.); alphanumeric identifiers (36L7, v2.1.0); quoted text (a quoted command, a
formula, a log line); titles, headings, placard and label text ("see Testing and Fault
Isolation"); proper nouns of people, organizations, and places.
*Adaptation:* a code span (`kubectl get pods -n prod`), a path, a URL, an env var, a version
string — one word each. Quoted text is also frozen: never "fix" the grammar or spelling
inside quoted output, UI labels, or error messages.

**8.7 — Hyphenated words count as one word.**

---

## Section 9 — Writing practices

**9.1 — When a word-for-word replacement does not work, change the sentence construction.**
Swapping a banned word for an approved one is the easy case ("acceptable" → "permitted").
When no same-part-of-speech alternative exists, rethink the sentence around the meaning:
- "The oil level must be visible." → "Make sure that you can see the oil level."
- "Service life can be uncertain." → "It is possible that the service life will be shorter
  than usual."
Always ask: what does the word mean here, and what must the reader do? Then write that.
Rewriting one sentence may force changes around it — check the neighbors. Sometimes the best
fix is structural (the standard's example moves an instruction into a table heading).

**9.2 — Use each approved word correctly** — approved meaning, approved part of speech.
Watch words with restricted meanings: "follow" = come after (use "obey" for instructions);
"wear" = abrade (use "put on" for clothing); "see" = with your eyes (use "make sure" for
verification); "turn" = rotate (use "change to" for state); "above/below" = physical position
(use "more/less than" for limits); "go down" = physical movement (use "decrease").

**9.3 — Do not build phrasal verbs from approved words.**
A verb plus a preposition makes a new, idiomatic meaning that the parts do not carry:
"put out the fire" → "extinguish the fire"; "give off fumes" → "release fumes".
*Adaptation:* "spin up an instance" → "start an instance"; "tear down the stack" → "delete
the stack"; "bring up the cluster" → "start the cluster"; "kick off the build" → "start the
build"; "wire up the handler" → "connect the handler"; "figure out" → "find". (A few
phrasal verbs are themselves the established technical term — "roll back a deployment",
"log in", "check out a branch" — keep those, per rule 1.8.)

**9.4 — Use consistent wording and terminology.**
The same action gets the same sentence, every time it occurs. If step 2 says "Apply a small
quantity of oil to the threads of the two bolts", step 6 does not say "Lubricate the four
bolts" — it repeats the pattern with new numbers. Same item → same name; same action → same
wording. Readers stop parsing and start doing.
*Adaptation:* build step templates for repeated operations (restart X, edit config Y, verify
Z) and reuse them verbatim across runbooks.

### General recommendations (GR-1 to GR-8 — recommended, not rules)

**GR-1 — Keep the conjunction "that".** After make sure, show, recommend, mean, and similar
verbs, "that" marks where the clause starts and helps translation. "Make sure that the valve
is open", not "Make sure the valve is open".

**GR-2 — Watch "with".** "Install the panel with the green fasteners" has three readings
(panel that has them / together with them / using them). If context does not settle it,
rewrite: "Use the green fasteners to install the panel" — but keep the primary action verb
as the main verb: "Seal the opening with tool TS9867", not "Use tool TS9867 to seal ...".

**GR-3 — Replace ambiguous pronouns with the noun.** "If you engage the pins incorrectly
with the seats, they can become damaged." — which? Write "the pins", "the seats", or both.

**GR-4 — "This" must have one clear referent.** After a multi-clause sentence, "This causes
..." is ambiguous — restate the cause: "If the cover is locked, damage to the probe can
occur."

**GR-5 — False friends.** If English is not your first language, confirm that a
similar-looking word means what you think ("disposition" is not an instruction).

**GR-6 — No Latin abbreviations.** e.g. → for example; i.e. → that is; etc. → drop it, name
the rest, or write "and so on"; via → through/with; vs. → against.

**GR-7 — Inclusive, gender-neutral language.** "he"/"she" are not in the STE dictionary —
write "you", the role ("the operator"), or they/them.

**GR-8 — Possessive form.** "The manufacturer's instructions" is permitted, but "the
instructions of the manufacturer" is easier for non-native readers. If unsure, avoid the
apostrophe form.
