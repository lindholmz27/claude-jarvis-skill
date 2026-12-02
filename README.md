# jarvis: a Claude Code skill for managing a dev portfolio

A Claude Code skill that turns a folder into a self-maintaining developer portfolio: an Obsidian
vault as the source of truth for projects, skills, and progress logs; a generated public "hub"
repo for employers; and per-project repo clones split out with their git history intact.

## Why

Keeping a portfolio up to date usually means hand-editing a README every time something ships,
or letting it rot instead. This skill treats the portfolio like a small build pipeline:

- **The vault is the source of truth.** Projects, skills, and dated log entries live in
  Markdown notes with frontmatter, linked with Obsidian `[[wikilinks]]`.
- **The hub is always generated, never hand-edited.** `hub/README.md` and `hub/projects/*.md`
  are rebuilt from the vault on every sync, so the public page and the private notes never
  drift apart.
- **Each project is its own repo.** Splitting projects out (keeping history, via
  `git subtree split` or `git filter-repo`) keeps them independently cloneable instead of
  buried in one monolith.
- **Privacy and safety checks run before every push:** secrets scanning across full history
  (not just the diff), a check for a machine's default git identity leaking a sensitive email
  into commit metadata, and an explicit stop-and-ask before publishing anything that looks like
  it belongs to an employer or client rather than the user.

## Usage

Copy this repo into `~/.claude/skills/jarvis/`, then from a portfolio folder (e.g. `~/Desktop/portfolio/`):

```
/jarvis
add a new project called my-cool-app
sync my portfolio to GitHub
log what I learned today
audit my skills
```

Point a project's own `CLAUDE.md` at this skill (or drop this folder directly into
`~/.claude/skills/`) and Claude Code picks up the right behavior for all of the above — either
automatically from plain English, or explicitly via `/jarvis`.

## Repository layout

```
SKILL.md                        # trigger description + core rules + common-requests dispatch
references/
  first-time-setup.md           # scaffolding a brand-new portfolio folder, step by step
  templates.md                  # the three vault note templates (Project, Skill, Log)
  publishing.md                 # vault → hub rules, hub structure, and pre-publish checks
```
