# Unslop your UI

An agent skill that reviews, fixes and designs interfaces using 30 concrete rules, each with an exception and a check.

![Before: five lift inspections, each with a colored badge. After: routine statuses are plain text and only the overdue car park lift has a badge.](docs/images/exceptions.svg)

*Rule 06: badges are for exceptions. The overdue lift is the only row that needs attention.*

The rule topics and their original before/after examples come from **[Gokhan Kurt](https://x.com/gkurttech)**’s video series *How to unslop your UI*. This is an independent project that Gokhan Kurt has not endorsed. [Full credits](#credits)

## Install

For Claude Code, Codex and Cursor:

```bash
npx skills add yanlkm/unslop-your-ui
```

This uses Vercel’s [`skills`](https://www.npmjs.com/package/skills) command-line tool.

### Copy it by hand

| Tool | Personal folder | Project folder |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |

This example installs it for Claude Code. For another tool or a single project, replace `~/.claude/skills` with the folder from the table:

```bash
git clone https://github.com/yanlkm/unslop-your-ui.git
mkdir -p ~/.claude/skills
cp -R unslop-your-ui/skills/unslop-your-ui ~/.claude/skills/
```

Keep the installed folder named `unslop-your-ui`, because it must match the name in `SKILL.md`.

Any other agent that reads the `SKILL.md` format can use the skill. Check its documentation for the right folder.

The format is compatible with these three tools, but the skill has not been tried in each of them yet.

## Use

Describe the screen and what you want. You can also call the skill by name with `/unslop-your-ui`.

| Request | What to expect |
|---|---|
| “Unslop this screen: `src/pages/Billing.tsx`” | Edits to the code, then a list of what was checked and what was not |
| “Audit this screenshot. Don’t change anything.” | Findings in order of impact, each with evidence, a fix and a pass condition |
| “Design a mobile screen for a mechanic to start the next repair, often offline.” | A working screen or a specification detailed enough to build |
| « Audite cet écran de paiement et dis-moi quoi corriger en premier. » | The same audit, written in French |

An audit request is read-only. The skill instructs the agent to edit files only when you ask for a change.

## What it covers

### [Hierarchy and action](skills/unslop-your-ui/references/hierarchy.md)

Stripes, repeated blocks, badges, contrast, color and the main action. Rules 01, 05, 06, 11, 24 and 26.

![Before: Preview, Duplicate, Export and Publish survey are four identical solid buttons. After: only Publish survey is solid, the others are outlined.](docs/images/primary-action.svg)

### [Language and trust](skills/unslop-your-ui/references/language.md)

Labels, help text, headings, button names, published numbers and inflated claims. Rules 02, 04, 14, 16, 18, 19, 22 and 27.

![Before: three buttons read Continue, Done and Yes. After: they read Publish episode, Send studio link and Delete jingle.](docs/images/button-labels.svg)

### [Interaction](skills/unslop-your-ui/references/interaction.md)

Dialogs, clickable rows, familiar patterns, consistent controls and hover. Rules 03, 08, 09, 20 and 25.

![Before: three on/off door settings use a switch, a Disable button and a dropdown. After: all three use a labeled switch.](docs/images/same-control.svg)

### [States and data](skills/unslop-your-ui/references/states.md)

Layout shift, loading and empty states, live indicators, dates and amounts. Rules 07, 10, 13 and 23.

![Before: dates and volumes use a different format on every row. After: every date reads like Nov 3, 2026 and volumes are right-aligned in litres.](docs/images/dates-and-numbers.svg)

### [Composition](skills/unslop-your-ui/references/composition.md)

Icons, scrolling, type sizes, photos, borders, page width and alignment. Rules 12, 15, 17, 21, 28, 29 and 30.

![Before: the title, fields and button of a mooring form each start at a different left edge. After: they share the same left and right edges.](docs/images/form-alignment.svg)

## How it is built

- **Rules are heuristics.** Each one states when not to apply it and how to check the result. A colored stripe is fine on a selected row, for example, if another cue also shows the selection.
- **[SKILL.md](skills/unslop-your-ui/SKILL.md) holds the method and a short version of every rule.** The agent opens the longer files only when a task needs them. Two of them go beyond the rules: [design decisions](skills/unslop-your-ui/references/design.md) and [implementation and verification](skills/unslop-your-ui/references/verification.md).
- **[Three worked examples](skills/unslop-your-ui/examples/worked.md)** show an audit, a new screen and a refactor.
- **[Thirteen test cases](skills/unslop-your-ui/examples/calibration.md)** define what a good answer must contain and what counts as a failure. They are specifications. No measured results are published here.

## Contribute

Open an issue with the screen, the rule number and what went wrong. A case where a rule gave bad advice is especially useful, because it can become an exception.

For a new rule, follow [Extending the skill](skills/unslop-your-ui/references/sources.md#extending-the-skill). Keep existing rule numbers, and include an exception, a check and a source. Only submit images you made or have permission to share.

## Credits

**Gokhan Kurt** ([X](https://x.com/gkurttech), [GitHub](https://github.com/gkurt)) created the video series *How to unslop your UI*. The topics of the 30 rules and their before/after examples come from it:

- [Part 1](https://x.com/gkurttech/status/2136014514784989589), rules 01 to 10
- [Part 2](https://x.com/gkurttech/status/2136422260567314558), rules 11 to 20
- Part 3, rules 21 to 30. The direct link is not known yet, so see [the author’s X profile](https://x.com/gkurttech).

**[yanlkm](https://github.com/yanlkm)** turned them into a skill and wrote the method, exceptions, checks and test cases.

The illustrations in this repository were drawn for it, with invented products and data. No video or screenshot from the series is included. The [source index](skills/unslop-your-ui/references/sources.md) links each rule to its video part and timecodes.

## License

[MIT](LICENSE). It covers the original text and illustrations of this repository. It does not cover Gokhan Kurt’s videos, images or titles.
