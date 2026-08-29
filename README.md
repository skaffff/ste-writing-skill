# ste-writing — Simplified Technical English for Claude

A Claude skill that makes Claude write documentation in Simplified Technical English (STE)
style: short, unambiguous sentences that every reader understands on the first read —
including tired, stressed, and non-native-English readers.

The rules come from **ASD-STE100 Issue 9** (January 2025), the controlled-language standard
for aerospace technical documentation, distilled and adapted for software prose: READMEs,
docs pages, docstrings, runbooks, operational procedures, install and migration guides,
design docs, and plans.

This README obeys the skill it describes.

## What the skill does

When the skill is active, Claude:

- Writes instructions in the imperative — one action per sentence, condition first
- Keeps sentences short: 20 words for an instruction, 25 for a descriptive sentence
- Uses the active voice and simple tenses only
- Uses one term for one concept, everywhere in the document
- Replaces vague or fancy words: "prior to" → "before", "utilize" → "use",
  "e.g." → "for example"
- Unwinds noun piles ("database connection pool timeout configuration")
- Keeps notes informational, puts limits inline in the step, and writes warnings as a
  command plus its consequence
- Never changes code, identifiers, CLI names, flags, paths, or quoted output

Example:

> **Before:** Prior to deploying, it should be ensured that the staging environment
> configuration validation checks have been performed successfully.
>
> **After:** Before you deploy, make sure that the configuration validation checks for the
> staging environment are successful.

> **Before:** NOTE: Make sure the feature flags are synced before the rollout, otherwise the
> service may end up in an inconsistent state.
>
> **After:** CAUTION: Sync the feature flags before the deployment. If the feature flags are
> not synced, the service can become inconsistent.

## What is inside

| File | Content | When Claude loads it |
|---|---|---|
| [SKILL.md](SKILL.md) | 30 condensed rules, quick-substitution table, self-check list | When the skill triggers |
| [references/rules.md](references/rules.md) | All 53 ASD-STE100 rules and 8 recommendations, each with a software adaptation and examples | On demand, for detail |
| [references/word-list.md](references/word-list.md) | Full substitution tables, the ~190 approved verbs, software technical verbs, restricted-meaning traps | On demand, for word choices |

## Installation

### Claude Code — personal (all your projects)

```bash
git clone https://github.com/skaffff/ste-writing-skill.git ~/.claude/skills/ste-writing
```

### Claude Code — one project (shared with your team)

```bash
git clone https://github.com/skaffff/ste-writing-skill.git .claude/skills/ste-writing
```

Then remove the `.git` directory and commit the files, or add the repository as a
submodule.

### Other Claude surfaces

The folder is a standard Agent Skill (a `SKILL.md` with YAML frontmatter plus reference
files). Any surface that supports custom skills can load it — for claude.ai, compress the
folder into a zip file and upload it as a custom skill in the capabilities settings.

## Usage

Start a new session after installation. The skill triggers automatically when Claude writes
or edits documentation. You can also:

- Invoke it directly: `/ste-writing`
- Ask for a review: "Review docs/runbook.md against the STE rules"
- Ask for a rewrite: "Rewrite this section in STE style"

## Scope and limits

- The rules apply to prose only. Code blocks, identifiers, API names, and quoted output stay
  exactly as the system spells them.
- Your house style wins on conflict. If your project uses RFC 2119 keywords (MUST/SHOULD/MAY)
  or its own glossary, Claude keeps them and applies the rest.
- Established software terms win over dictionary substitutions ("deploy", "roll back", and
  "press Enter" stay legal). This is the standard's own rule 1.8 at work.
- The goal is clear writing in the spirit of STE, not certified STE compliance.

## Attribution and disclaimer

The idea for this skill comes from Doogal Simpson ([doogal.dev](https://doogal.dev/)), who
proposed Simplified Technical English as the fix for AI-agent jargon. Refer to his article
[Fix AI Agent Jargon with Simplified Technical
English](https://doogal.dev/enforce-simplified-technical-english-ai-agents).

This is an unofficial distillation of ASD-STE100 Issue 9 for software documentation. It is
not affiliated with, or endorsed by, the Aerospace, Security and Defence Industries
Association of Europe (ASD). ASD-STE100 Simplified Technical English is a registered
trademark of ASD.

This repository contains no text from the standard itself — the rules are paraphrased, and
the examples are original. To get the official specification, free of charge, refer to
[asd-ste100.org](https://www.asd-ste100.org).
