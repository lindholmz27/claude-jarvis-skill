# Note templates

Vault notes use Obsidian `[[wikilinks]]`. Skills are linked from projects, so the graph view shows which projects back up which skills.

### `Templates/Project.md`
```markdown
---
type: project
title:
status: idea            # idea | in-progress | shipped | archived
visibility: public      # public | private
hub_listing: linked     # linked | unlinked | hidden
repo:                   # owner/name
repo_url:
demo_url:
skills: []              # e.g. ["[[React]]", "[[TypeScript]]"]
started:
updated:
featured: false         # true = show near the top of the hub
# --- auto fields (maintained by the portfolio manager during sync) ---
languages: []
last_commit:
tags: [project]
---

# {{title}}

## Summary
One or two sentences an employer can read in five seconds.

## What it does
- 

## How it's built
Architecture, key decisions, interesting problems solved. Link skills inline, e.g. [[React]].

## What I learned
- 

## Status / next steps
- 

## Private
Notes for me only. Never published.
```

### `Templates/Skill.md`
```markdown
---
type: skill
category: language      # language | framework | library | tool | platform | concept | soft-skill
level: learning         # learning | working | proficient | advanced
first_used:
tags: [skill]
---

# {{title}}

## Summary
What this skill is and how it's used.

## Projects
<!-- maintained by the portfolio manager: list of [[project]] links -->

## Notes & evidence
Courses, certificates, articles, milestones.

## Private
Notes for me only. Never published.
```

### `Templates/Log.md`
```markdown
---
type: log
date:
projects: []
skills: []
tags: [log]
---

# {{date}}

## What I did
- 

## What I learned
- 
```
