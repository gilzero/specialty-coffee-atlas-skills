> **Archived 2026-12-04.** Development continues in a private monorepo. This repository stays available at its last published version, so `npx skills add gilzero/specialty-coffee-atlas-skills` still installs it.

# specialty-coffee-atlas-skills

Agent skills for curating city specialty-coffee atlases — keeping café listings independent, open, accurate and illustrated with real, properly credited photos.

Extracted from building the 香港咖啡圖鑑 Hong Kong Specialty Coffee Atlas (2026), and written to be reused for other cities.

## Skills

| Skill | What it does |
| --- | --- |
| [`specialty-coffee-atlas`](skills/specialty-coffee-atlas/SKILL.md) | Entry bar, evidence ladder for "open today", closure workflow, photo and Instagram rules, map-platform data policy, editorial rules, Editor's Picks, and how to enforce the bar in tests |

City profiles: [Hong Kong](skills/specialty-coffee-atlas/references/cities/hong-kong.md) (verified in use) and [Melbourne](skills/specialty-coffee-atlas/references/cities/melbourne.md) (starter). New city: fill in the [city profile template](skills/specialty-coffee-atlas/references/city-profile-template.md).

## Install

With the [skills CLI](https://skills.sh/) (Claude Code, Codex, Cursor, Cline, Amp and other agents):

```bash
npx skills add gilzero/specialty-coffee-atlas-skills
```

Add `-g` to install for your user instead of the current project, and `-y` to skip prompts. To pick the skill explicitly:

```bash
npx skills add gilzero/specialty-coffee-atlas-skills@specialty-coffee-atlas
```

Manual install (Claude Code):

```bash
git clone https://github.com/gilzero/specialty-coffee-atlas-skills.git
cp -R specialty-coffee-atlas-skills/skills/specialty-coffee-atlas ~/.claude/skills/
```

## Layout

```
skills/specialty-coffee-atlas/
├── SKILL.md                         # workflow and rules
└── references/
    ├── city-profile-template.md     # fill in for a new city
    ├── cities/hong-kong.md
    ├── cities/melbourne.md
    ├── closure-checklist.md         # removing a café without breaking walks, quizzes, guides
    ├── verification-and-tests.md    # verification records and tests that enforce the bar
    └── lessons.md                   # mistakes already made once
```
