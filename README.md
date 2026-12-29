# Skills

A personal collection of reusable [Claude Code](https://claude.com/claude-code) skills. They are **generic**: meant to be used in any project.

## Available skills

| Skill | What it does |
|---|---|
| [ux-psychology-laws](skills/ux-psychology-laws/) | Creates and reviews screens and flows applying laws of psychology to UX: Jakob, Fitts, Miller, Hick, Postel, Tesler, Peak-End, Aesthetic-Usability, Von Restorff and Doherty. |
| [tidying](skills/tidying/) | Spots small structural cleanups during a task or code review and suggests keeping them separate from behavior changes. |

Each skill lives in its own folder inside [`skills/`](skills/) and has a README explaining what it does.

## Install

### As a Claude Code plugin (recommended)

Inside Claude Code:

```
/plugin marketplace add marlonseben1/skills
/plugin install marlonseben-skills@marlonseben
```

Or from the terminal:

```bash
claude plugin marketplace add marlonseben1/skills
claude plugin install marlonseben-skills@marlonseben
```

This installs every skill in this repository. Plugin skills are namespaced, so you can also call them directly, e.g. `/marlonseben-skills:tidying`.

To get new versions, run `/plugin marketplace update marlonseben`.

### Manually, one skill at a time

Run from the root of this repository, replacing `ux-psychology-laws` with the skill you want:

```bash
# available in every project
mkdir -p ~/.claude/skills
ln -s "$(pwd)/skills/ux-psychology-laws" ~/.claude/skills/ux-psychology-laws

# only in a specific project
mkdir -p /path/to/project/.claude/skills
cp -r skills/ux-psychology-laws /path/to/project/.claude/skills/
```

The symlink points to this folder: if you move or rename the repository, create it again.

## Releasing

Plugin users only receive changes when the version goes up. After changing or adding a skill, bump `version` in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) following [semver](https://semver.org/): patch for fixes, minor for a new skill, major for a removed or renamed skill. Then check the manifests with `claude plugin validate .`.
