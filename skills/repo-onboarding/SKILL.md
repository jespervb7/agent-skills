---
name: repo-onboarding
description: Scans a git repository and sets up GitHub best-practice scaffolding — README, LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY.md, .gitignore, .gitattributes, .editorconfig, issue templates, PR template, CODEOWNERS, Dependabot, AI assistant instructions (CLAUDE.md / GitHub Copilot instructions), and language tooling such as Python's pyproject.toml + pre-commit + pytest + CI workflow. ALWAYS asks clarifying questions (license/visibility, stack, which AI tooling files, solo vs team, CI now-or-later, which optional extras) BEFORE creating a single file, and skips questions for anything already present in the repo. Use this whenever the user asks to "onboard this repo", "set up repo best practices", "add standard GitHub files", "scaffold a new repository", or wants CONTRIBUTING/SECURITY/issue templates/Dependabot/CI/CLAUDE.md added to a project — even if they only mention one of those pieces, since it's worth checking what else is missing.
---

# Repository onboarding

Turns a bare or partially-set-up repo into one with standard GitHub
community files, security/contributor docs, AI-assistant instructions,
and (for supported stacks) baseline dev tooling — the same scaffolding
a well-run open-source or team repo has. The whole point is to save the
user from having to know/remember this checklist themselves, not to
mechanically dump every possible file into every repo: several steps
below exist specifically to find out what this repo and this user
actually need before anything is written.

**Never overwrite an existing file without the user's explicit OK.**
If something already exists (even a one-line README), that's the
user's content — improve or extend it deliberately, don't clobber it.

**Never run `git add`/`git commit` as part of this skill.** Create the
files and let the user review the diff and commit themselves, exactly
as you would for any other change to their repo.

## Step 1 — Scan before asking anything

Before writing a single question, look at what's actually there so you
only ask about genuine gaps and genuine decisions:

```bash
git rev-parse --is-inside-work-tree   # confirm it's a git repo at all
git remote get-url origin             # parse owner/repo if it's a GitHub remote
git branch --show-current             # default branch, fallback to main
```

Then check for the presence of (don't recreate what's already there —
just note it in your final summary as "already present, left as-is"):

- `README.md` — read it if present; you'll need its content/purpose to
  write the AI-instruction files later.
- `LICENSE*`
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`
- `.gitignore`, `.gitattributes`, `.editorconfig`
- `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`,
  `.github/CODEOWNERS`, `.github/dependabot.yml`
- `.github/workflows/*.yml` (any existing CI)
- `CLAUDE.md`, `.github/copilot-instructions.md`, `.cursor/rules/` or
  `.cursorrules`
- Language/stack signal: `pyproject.toml`/`requirements.txt` (Python),
  `package.json` (Node), `go.mod` (Go), `Cargo.toml` (Rust), or none of
  these (docs-only / not-yet-started repo)
- `.pre-commit-config.yaml`, `.vscode/extensions.json`
- A tests directory (`tests/`, `test/`, `__tests__/`)

If the repo isn't a git repository yet, tell the user and offer to
`git init` before continuing (don't do it silently).

## Step 2 — Ask clarifying questions (always, before writing files)

If your environment has a structured question tool (e.g. Claude Code's
`AskUserQuestion`), use it; otherwise just ask directly in chat and wait
for the reply before writing anything. Split into two batches/messages
so you're not asking more than ~4 things at once. **Skip any question
where the scan already gives you a confident answer** — e.g. don't ask
"what stack is this" if
`pyproject.toml` already exists, don't ask about AI tooling files that
already exist and just note you'll leave them. Mention briefly why
you're asking each thing if it's not obvious (this is a real decision,
not busywork).

**Batch 1 — decisions that shape almost everything else:**

1. **License / visibility** — options roughly: "MIT (open source)",
   "Private/proprietary notice (personal or internal, not for reuse)",
   "No LICENSE file (skip it)". This determines the LICENSE file *and*
   colors CODE_OF_CONDUCT/CONTRIBUTING tone (community project vs solo
   repo that happens to be on GitHub).
2. **Primary language/stack** — only ask if not already evident. This
   determines which tooling templates apply (`pyproject.toml` +
   ruff/black/pytest for Python; ask the user what they'd like for
   Node/Go/Rust/other since this skill only ships canned templates for
   Python today — see "Other stacks" below).
3. **AI assistant instructions** (multiSelect) — "Claude Code
   (CLAUDE.md)", "GitHub Copilot (.github/copilot-instructions.md)",
   "Both", "Neither". Don't assume — some users use neither tool.
4. **Solo project or team/open-source** — affects whether CODEOWNERS
   and a more formal CODE_OF_CONDUCT pull their weight, versus being
   pure ceremony for a personal repo.

**Batch 2 — optional extras (don't default to "add everything"):**

1. **Which optional extras would you like?** (multiSelect) — offer:
   "Dependabot (dependency + Actions version updates)", "Pre-commit
   hooks + linter/formatter config", ".editorconfig + .gitattributes
   (consistent formatting/line-endings)", "VS Code recommended
   extensions", "Empty tests/ folder with a README stub". Skip any item
   already present.
2. **CI workflow timing** — only ask if a stack was chosen and no CI
   exists yet: "Add a CI workflow now (lint/test on push+PR)" vs "Hold
   off until there's actual code" (a lint/test job on an empty repo
   mostly just proves the tooling itself is wired correctly — reasonable
   either way, but let the user pick).

If the user's original request already answered some of these (e.g.
they said "add MIT license and CI"), don't re-ask that one — treat it
as answered and only ask the rest.

## Step 3 — Create the files

Resolve these placeholders once, from Step 1's scan, before touching
any asset file:

- `{{OWNER}}` — from the git remote (`github.com/<owner>/<repo>` →
  `@<owner>`) if it's a GitHub remote and clearly a personal account;
  otherwise ask the user what to put here rather than guessing (a
  wrong CODEOWNERS/LICENSE name is worse than asking).
- `{{YEAR}}` — current year.
- `{{DEFAULT_BRANCH}}` — from `git branch --show-current`, else `main`.
- `{{PROJECT_SLUG}}` / `{{PROJECT_DESCRIPTION}}` — from the repo name
  and README.
- `{{PYTHON_VERSION}}` / `{{PYTHON_VERSION_NODOT}}` — ask, or default to
  a recent stable version (e.g. `3.11` / `311`) if the user has no
  preference.
- `{{SOURCE_DIR}}` — wherever the repo's code actually/will live (often
  `src/`); infer from the scan or ask.

This skill's own directory has an `assets/` folder with the fixed
templates below. Read each one, substitute placeholders, and write the
result to the target path in the repo. For files with no placeholders
left after substitution, write them as-is.

| Asset | Target | Notes |
|---|---|---|
| `LICENSE_mit.txt` | `LICENSE` | if MIT chosen |
| `LICENSE_private.txt` | `LICENSE` | if private/proprietary chosen |
| `CODE_OF_CONDUCT.md` | `CODE_OF_CONDUCT.md` | fill `{{PROJECT_INTRO_LINE}}`/`{{CONTACT}}` per solo-vs-team answer |
| `SECURITY.md` | `SECURITY.md` | fill `{{CREDENTIALS_INTRO}}`/`{{REPORTING_SECTION}}` — see below |
| `gitignore_core.txt` + `gitignore_<stack>.txt` | `.gitignore` | concatenate core + stack-specific block(s) |
| `gitattributes.txt` | `.gitattributes` | only if the user picked this extra |
| `editorconfig.txt` (+ `editorconfig_python.txt` if Python) | `.editorconfig` | only if picked |
| `dependabot.yml` (+ append `dependabot_ecosystem_<pip\|npm>.txt` under `updates:` if applicable stack) | `.github/dependabot.yml` | only if picked |
| `PULL_REQUEST_TEMPLATE.md` | `.github/PULL_REQUEST_TEMPLATE.md` | fill `{{EXTRA_CHECKLIST_ITEMS}}` (e.g. "- [ ] Tests added/updated" for team projects, or drop the line for solo) |
| `ISSUE_TEMPLATE_*.yml` | `.github/ISSUE_TEMPLATE/*.yml` | always include if adding issue templates |
| `CODEOWNERS` | `.github/CODEOWNERS` | only if team/solo-but-wants-it; fill `{{OWNERS}}` |
| `pyproject.toml`, `pre-commit-config.yaml` → `.pre-commit-config.yaml`, `ci-python.yml` → `.github/workflows/ci.yml`, `tests_README.md` → `tests/README.md` | — | Python stack only, per the extras/CI answers |
| `vscode_extensions_python.json` or `vscode_extensions_generic.json` | `.vscode/extensions.json` | only if picked; also add `.vscode/*` / `!.vscode/extensions.json` to `.gitignore` so personal VS Code settings stay untracked |
| A `.python-version` file with just the chosen version | `.python-version` | Python stack only |

Fill the two SECURITY.md placeholders based on what you learned:
- `{{CREDENTIALS_INTRO}}`: one or two sentences naming the actual
  secrets this repo's automation touches (e.g. "This repository
  contains automation that connects to \<service\>. Treat any
  credentials it uses (API keys, tokens, service account files) as
  sensitive.") — genuinely written for *this* repo, not boilerplate.
- `{{REPORTING_SECTION}}`: for a personal repo, point at GitHub Security
  Advisories or direct contact; for a team/open-source project, give a
  real reporting channel (ask the user if unclear — don't invent an
  email address or process).

### README, CONTRIBUTING, CLAUDE.md, copilot-instructions.md — compose, don't template

These four need to actually describe *this* repository, so write them
directly rather than filling a canned template:

- **README.md**: if one exists, extend it (repo layout, contributing/
  security pointers, license line) rather than replacing its voice.
  Link to `CONTRIBUTING.md`/`SECURITY.md`/`LICENSE` once they exist.
- **CONTRIBUTING.md**: repo layout, a "getting started" section with
  the actual venv/install commands for the chosen stack (e.g. for
  Python, `python -m venv .venv` + the OS-appropriate activate command
  for both PowerShell and macOS/Linux, then `pip install -e .` and
  `pre-commit install` if pre-commit was added), and any conventions
  decided above (formatter/linter, test layout).
- **CLAUDE.md** / **copilot-instructions.md**: same underlying content
  for both (Copilot's file is the same idea, different tool) — what the
  repo is, its layout, tooling/conventions, and a credentials-handling
  note if the repo touches secrets. Keep this file honest about the
  repo's actual current state (e.g. "no code yet, don't assume a build
  system exists" for a brand-new repo) rather than describing an
  idealized future state. Only create the ones the user asked for in
  Step 2.

### Other stacks (not Python)

This skill ships full tooling templates only for Python. If the user
picked Node/Go/Rust/other and wants equivalent tooling (manifest file,
linter/formatter config, test runner, CI), apply the same *pattern* —
one manifest file, one lint/format config, a `tests/` convention, a CI
workflow mirroring `ci-python.yml`'s structure (checkout → setup
language → install → lint → format-check → test, tolerant of "no tests
yet") — but write it for real using that ecosystem's actual idiomatic
tools; don't guess at Python-shaped equivalents. Ask the user which
linter/formatter/test runner they want if it's not obvious.

## Step 4 — Summarize

List what was created, what was left alone because it already existed,
and what was deliberately skipped because the user didn't opt in.
Explicitly call out anything that needs doing in the GitHub UI instead
of a file (branch protection on the default branch, enabling Dependabot
security alerts, repo description/topics) — these can't be scripted
from here. Remind the user nothing has been committed yet.
