# First-time setup

Do these steps in order, and confirm with the user at each point marked ⚠️.

### 1. Check the environment
- Confirm `git --version` and `gh auth status` work, and get the GitHub username.
- If more than one `gh` account is authenticated, confirm which one should own the portfolio before going further.
- Check whether `git filter-repo` is installed. If it isn't, use the built-in `git subtree split`.

### 2. Create the structure
- Create `vault/` with `Projects/`, `Skills/`, `Log/`, `Templates/`, plus `Home.md` and `About Me.md`.
- Write the three templates from `references/templates.md` into `vault/Templates/`.
- Ask for the contents of `About Me.md`: a short bio, what roles the user is looking for, and contact links (email, LinkedIn, etc.) — confirm before publishing any email address, since a personal/work email is often sensitive.

### 3. Take inventory
- Clone the existing hub-candidate repo (if one exists) into a temporary folder.
- List the projects inside it (top-level folders or whatever structure it uses), with a one-line guess at what each one is.
- Also run `gh repo list <username> --limit 100` and show any other repos owned.
- ⚠️ Ask which projects and repos to include, and for each one:
  - repo name
  - public or private
  - for private repos, how it should show in the hub: **unlinked** (listed with description and skills, no link, "private — walkthrough available on request") or **hidden** (vault only)
  - a one-line description, if a good one can't be worked out automatically

### 4. Split projects into their own repos (keeping history)
For each project folder inside the old combined repo:
- Split out its history, using either:
  - `git subtree split --prefix=<folder> -b split/<name>`, or
  - `git filter-repo --subdirectory-filter <folder>` on a fresh clone.
- ⚠️ Show the repo name, visibility, and commit count, then wait for a yes.
- `gh repo create <name> --public|--private`, push the split history as `main`, and clone it into `projects/<name>/`.
- Check that every project has a `.gitignore` and that no secrets are in its history (see `references/publishing.md`). If anything is found, stop and report it before pushing.

### 5. Turn the old repo into the hub
- ⚠️ Explain that this step removes the project folders from the old repo's current files. Their history stays in the old commits and in the new per-project repos. Wait for a yes.
- Clone the old repo into `hub/`, remove the old project folders, and generate the hub (see `references/publishing.md`).

### 6. Build the vault
- Create a project note for every included project (filled from its README and code, plus what the user said).
- Detect skills from each repo (languages, frameworks, major libraries, tools such as Docker or CI). Show the list and let the user add, remove, or rename before creating the skill notes.
- Link each project to its skills, and fill in `Home.md`.
- Create today's log entry: "Set up portfolio manager."

### 7. Publish
- Run the pre-publish checks, show a summary of the hub diff, and ⚠️ wait for a yes before pushing.
- Finish by reminding the user to open `vault/` in Obsidian ("Open folder as vault") and check the graph view.

## Adding an existing local project later

Not every project starts inside the old combined repo — some will already exist elsewhere on disk as their own git repo (or no repo at all). When asked to add one of these:

1. Locate it, and check its `git remote -v`. If the remote (or package metadata, app ID, etc.) points to an organization that isn't the user's own, stop and confirm they have clearance to publish it before doing anything else (see Core rule 6 in `SKILL.md`).
2. Scan tracked files *and* full history (`git log -p`) for secrets and for the machine's default git identity leaking a sensitive email.
3. Watch for unrelated files sitting in the same working directory that aren't actually part of the project (stray folders, other people's `.env` files) — exclude them and flag them to the user rather than assuming they belong.
4. Decide with the user whether to carry over full git history or push a fresh single commit — a fresh snapshot is the safer default for anything connected to an employer or client.
5. Create the new repo, push, clone into `projects/<name>/`, then build the vault note and skill notes as usual.
