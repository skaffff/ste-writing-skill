# STE word choices for software documentation

Distilled from Part 2 (Dictionary) of ASD-STE100 Issue 9. The full dictionary approves ~875
general words and lists ~1,274 unapproved words with approved alternatives. This file keeps
what matters for software prose: the substitution tables, the approved verb palette, the
software technical verbs, and the approved words with restricted meanings.

How to decide on any word not listed here:
1. Is it a technical name or term of your domain (API, product, established term of art)?
   → Use it, consistently (rule 1.8).
2. Is there a simpler, more frequent word with the same meaning? → Use the simpler word.
3. No clean one-word swap? → Rewrite the sentence around the meaning (rule 9.1).

## Substitution table (from the STE dictionary)

Alternatives verified against the Issue 9 dictionary and its "list of recurring errors".
"(rewrite)" means STE prescribes a different sentence construction, not a word swap.

| Not approved | Approved alternative | Example fix |
|---|---|---|
| acceptable | permitted | "A value of 2 mm is permitted." |
| accomplish, perform, execute, implement, carry out | do | "Do these steps." |
| achieve, obtain, acquire, reach | get | "Set the control to get maximum thrust." |
| additional | more | "This chapter gives more information." |
| adequate | sufficient | "Make sure that the capacity is sufficient." |
| alternate (adj) | alternative | |
| appropriate | applicable, correct | "Use the applicable tools." |
| assist | help | |
| attempt | try | "Try to find the defect." |
| avoid | prevent | "Prevent contact with the surface." |
| both | the two | "Remove the two bolts." |
| capability | function, can | "One generator can supply all systems." |
| check (v) | do a check of, make sure that | (software: "check" is an accepted technical verb — keeping it is fine) |
| commence, initiate | start | "Start the test at 2000 rpm." |
| comply with, follow (instructions) | obey | "Obey the safety instructions." |
| comprise, consist of | have, contain | "The assembly has these parts:" |
| consult | refer to | "Refer to the user manual." |
| damage (v) | cause damage to | "Do not cause damage to the sleeve." |
| desired | necessary, correct | "Add the necessary quantity." |
| determine | find | "Find the defects in the system." |
| enable (general prose) | let | "The fixture lets you disassemble the module." (software UI/flags: "enable/disable" are approved technical verbs — keep them) |
| encounter | find, there is/are | "If you find rough areas, remove them." |
| ensure, verify, establish | make sure that | "Make sure that the fittings are tight." |
| execute | do | (software: "run" as an industry technical verb) |
| fit (v) | install | |
| further | more | |
| have to | must, or bare imperative | |
| however | but | |
| in order to | to | ("in order to" is not in the dictionary; "to" is) |
| indicate | show, identify | "The pointer shows zero." |
| insert | put | "Put the card into the slot." |
| just | only (or delete) | "Only apply light pressure." |
| main | primary | "The primary cause of the failure is ..." |
| maintain | keep, hold, do maintenance on | "Keep the temperature at 70 °F." |
| may, might | can | "The service can return 429." |
| modify | change | |
| need, required | necessary | "If necessary, repeat the procedure" → "If it is necessary, do the procedure again." |
| note (v) | record | "Record the dimension." |
| notify | tell | "If you find cracks, tell the on-call engineer." |
| now | at this time | |
| obtain | get | |
| once (conjunction) | when | "When the unit is on its mounting, lock it." |
| people | persons, personnel | |
| perform | do | "Do the leak test." |
| portion | part | |
| press | push | (software: "press Enter" is an approved computer technical verb — keep it) |
| prior to | before | "Before you disconnect the hoses, drain the system." |
| proceed | continue | "Continue with the electrical test." |
| repeat | do ... again | "Do steps 3 thru 6 again." |
| rotate | turn | |
| secure (v) | attach, safety | "Attach the cable to the structure." |
| shall, should | must | "The client must retry at most three times." |
| simultaneously | at the same time | |
| since (causal) | because | "Because the test failed, the pipeline stops." |
| such as | for example | "Use applicable tools. For example, use a plastic mallet." |
| sufficient amount of | sufficient | |
| terminate | stop | "Stop the test after 2 seconds." |
| therefore | thus, as a result | |
| under / over (limits) | less than / more than | "The pressure must be less than 20 psi." (physical position keeps below/above) |
| upon | on, when | "When you set the lever to UP, ..." |
| utilize | use | "The software uses caching." |
| via | through, with | "Get access through panel 6." |
| whilst | while | |

## Software-doc additions (same spirit, not from the dictionary)

| Avoid | Write | Why |
|---|---|---|
| leverage | use | fancy synonym for use |
| spin up / bring up | start | phrasal verb (9.3) |
| tear down / bring down | delete, stop | phrasal verb |
| kick off | start | phrasal verb |
| figure out | find | phrasal verb |
| wire up / hook up | connect | phrasal verb |
| end up | become, result in → "the result is" | phrasal verb |
| make sure to X | make sure that you X, or bare imperative | keeps "that" (GR-1) |
| simply, just, easily, obviously | (delete) | if it is simple, the short sentence shows it |
| please | (delete) | instructions are imperative, not polite requests |
| note that X | X, or "NOTE: X" | filler |
| in the event that / in case | if | |
| at this point / at this juncture | then, at this time | |
| a number of / various | some, or give the number | vague |
| robust, powerful, seamless, easy | (delete or give the measurable fact) | marketing, not information |
| and/or | "X, Y, or both" | ambiguous |
| below / above (references) | "that follows" / "in step 3" (name the target) | position words are for physical position |

## The approved verb palette

The complete list of approved verbs in the Issue 9 dictionary. Write most actions with these
(plus your domain's technical verbs). If a verb you want is not here, check the substitution
tables, then rule 9.1 (rewrite).

absorb, accept, activate, adapt, add, adjust, agree, align, apply, arm, assemble, attach,
balance, be, become, bend, bleed, blow, bond, break, breathe, burn, bypass,
calculate, calibrate, can, cancel, cannot, catch, cause, change, charge, clean, close,
collect, come, come on, compare, complete, compress, connect, contact, contain, continue,
control, correct, count, cut,
deactivate, decrease, de-energize, deflate, defuel, deploy, disarm, disassemble, discard,
disconnect, disengage, divide, do, drain, drink, dry,
eat, eject, energize, engage, erase, examine, expand, extend, extinguish,
fall, feather, feel, fill, find, fire, flash, flow, flush, fold, follow, freeze,
get, give, go, go off, ground,
hang, have, hear, help, hit, hold,
identify, ignore, illuminate, include, increase, inflate, install, interchange, isolate,
keep, kill, know,
latch, let, lift, listen, lock, look, loosen, lower, lubricate,
make, make sure, measure, melt, mix, monitor, moor, move, multiply, must,
obey, occur, open, operate, override,
paint, park, point, polish, prepare, pressurize, prevent, protrude, pull, push, put, put on,
read, receive, recommend, record, recycle, refer, refuel, reject, release, remove, repair,
replace, retract,
rub, safety, schedule, seal, see, select, send, sense, set, shake, show, simulate, smell,
smoke, soak, speak, spill, spray, start, stay, stop, stow, subtract, supply, swallow,
tag, tap, tell, think, tighten, tilt, torque, touch, tow, transmit, try, tune, turn, twist,
unfold, unlock, unwind, use,
wait, walk, want, wear, weigh, will, wind, write

## Software technical verbs

STE rule 1.12, category 2 (computer processes and applications) explicitly approves:

- **Input/output:** click, digitize, enter, press, print, swipe, tap, type
- **UI and applications:** clear, close, copy, cut, delete, deselect, disable, drag,
  drag and drop, enable, encrypt, erase, filter, highlight, invalidate, maximize, minimize,
  navigate, open, paste, save, scroll, sort, store, validate, zoom in, zoom out
- **System operations:** abort, boot, communicate, debug, download, format, install, load,
  manage, process, reboot, update, upgrade, upload

Industry-standard software verbs that qualify as technical verbs under rule 1.8 (your
subject field approves them): run, build, compile, test, deploy, release, roll back, merge,
commit, push, pull, clone, checkout (git sense), configure, restart, retry, log in, log out,
mount, unmount, migrate, provision, scale, cache, parse, serialize, query, fetch, stream,
throttle, encode, decode, hash, sign.
Constraint (from 1.12): use them for their precise technical meaning only, and prefer a
plain approved verb when it carries the meaning ("find the error in the log", not "detect
the error" — but "the probe detects packet loss" is correct).

## Approved words with restricted meanings — common traps

| Word | Approved meaning only | For other meanings write |
|---|---|---|
| follow | come after in sequence/space | obey (instructions) |
| see | perceive with the eyes | make sure that, refer to |
| turn | rotate around an axis | change (state, color) |
| wear | become damaged by friction | put on, use (clothing/equipment) |
| above / below | physical position | more than / less than (limits) |
| about | concerned with | approximately (quantity), around (motion) |
| check | noun only in general STE ("do a check") | (software verb use is accepted) |
| test | noun only ("do a test of") | ("run the tests" avoids the issue) |
| damage | noun only | cause damage to |
| could | past ability only — never possibility | can ("an explosion can occur") |
| go down / go through | physical movement | decrease / (rewrite) |
| extend | increase in dimension or range | is applicable to (scope) |
