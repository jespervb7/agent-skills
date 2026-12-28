# GitHub Copilot instructions

This repo is a personal collection of [Agent Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) —
reusable `SKILL.md` instruction sets installed globally into other
projects via `gh skill install` or APM (see [README.md](../README.md)).
There is no application code or test suite — don't assume one exists.

## Layout

```
plugins/
  <name>/
    apm.yml           # plugin manifest for APM
    plugin.json       # plugin manifest for Claude and Copilot
    skills/<name>/
      SKILL.md        # required: YAML frontmatter (name, description) + instructions
      assets/         # optional: templates/files the skill reads and writes out
    .apm/instructions/  # optional: rules that apply to certain paths
apm.yml               # lists the plugins; `apm pack` generates the marketplace.json files
```

Current plugins are `repo-onboarding` and `writing-docs`, with one skill
each. Never edit the `marketplace.json` files by
hand; follow [Add or change a skill](../docs/add-a-skill.md#publish).

## Conventions

- Skill folder names are kebab-case and match the `name` field in that
  skill's `SKILL.md` frontmatter.
- `SKILL.md` frontmatter requires `name` and `description`. The
  `description` is what an agent uses to decide when to invoke the
  skill — write it specifically (what it does, when to use it), not
  generically.
- Keep a skill's instructions and its `assets/` templates in sync: if
  you change a placeholder name in `SKILL.md`'s text, update the asset
  files (and vice versa).
- CI (`.github/workflows/ci.yml`) checks that every
  `plugins/*/skills/*/SKILL.md` has valid, complete frontmatter and lints all YAML files with
  `yamllint` (config in `.yamllint.yml`). Run `yamllint .` locally
  before pushing if you touched any YAML.

## Credentials

Never commit secrets — see [SECURITY.md](../SECURITY.md). Skills in
this repo are instructions read by other AI agents; they should never
embed real API keys, tokens, or other credentials in `SKILL.md` or
`assets/`, even as examples.
