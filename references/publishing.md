# Publishing rules, hub generation, and pre-publish checks

## Publishing rules (vault → hub)

- **Visibility:**
  - `hub_listing: linked` → listed with a link to the repo (public repos only).
  - `hub_listing: unlinked` → listed with description and skills, no repo link. Note: if the repo is itself public, say so — it's still discoverable via the owner's GitHub profile/repo list even though the hub doesn't link to it. If it's genuinely private, mark it "Private repo — walkthrough available on request".
  - `hub_listing: hidden` → never appears in the hub.
  - A `visibility: private` repo can never be `linked`. If a note says otherwise, flag it and ask.
- **Never publish** anything under a `## Private` heading, the auto-field comments, or any frontmatter.
- **Links:** convert `[[wikilinks]]` to standard markdown. Link to the hub's own project/skill pages where they exist, otherwise use plain text.

## Generating the hub

The hub is rebuilt from the vault every time a sync is requested. Structure:

```
hub/
├── README.md          ← main page employers see
└── projects/
    └── <name>.md      ← one page per linked/unlinked project that has its own page
```

**`README.md`** contains, in order:
1. **Intro**, taken from `About Me.md`: name, short bio, what roles are wanted, contact links.
2. **Featured projects:** the `featured: true` projects, with summary and skills.
3. **All projects:** a table of name, one-line summary, key skills, status, and link (or "—"/"private").
4. **Skills:** grouped by category, each showing its level and the projects that use it.
5. **Recent activity:** the last ~5 log entries, one line each.
6. A small footer: "Last updated YYYY-MM-DD".

**`projects/<name>.md`** contains the project's public sections (Summary, What it does, How it's built, What I learned, Status) plus links to the repo and demo. Skip this file for `hidden` projects, and for `unlinked` projects unless the user asks for a detail page anyway.

Keep it clean and readable on GitHub: headings, short paragraphs, no emoji clutter.

## Pre-publish checks (run before every push)

1. **Secrets:** search staged changes (and full history, during setup or when onboarding an existing repo) for `.env` files, private keys, API keys and tokens (e.g. `sk-`, `ghp_`, `AKIA`, `-----BEGIN`), and passwords in config. If anything is found, stop and report it.
2. **Identity:** check `git config user.email` (and `git log --format=%ae` across history) for a machine-default email that shouldn't go public — e.g. a work email on a personal portfolio repo. Fix locally (per-repo `git config`, not global, so other work on the machine is unaffected) and confirm before any history-rewrite + force-push is needed to fix already-pushed commits.
3. **Privacy:** no private repo URLs and no `## Private` content in `hub/`.
4. **Links:** no broken relative links, and no leftover `[[wikilinks]]` in `hub/`.
5. **Diff summary:** show which files changed and a short description of each, then wait for a yes before pushing.

## Force-pushes and history rewrites

Rewriting history (e.g. `git filter-branch` to scrub a leaked value) and force-pushing are both high-impact, hard-to-reverse actions:
- Always get explicit confirmation before doing either, even if a related action was already approved.
- After a `filter-branch` (or similar) rewrite, clean up `refs/original/*` backup refs and expire the reflog before pushing, so `git log --all` doesn't still show the old, unwanted data as reachable.
- If a destructive command is blocked by a safety classifier or permission system, don't try to route around it — explain what's blocked and why, and give the user the exact command to run themselves (prefer a short form like `git push -f origin main` over a long one with the full URL spelled out, since long pasted commands can split across lines in some terminals and partially execute).
