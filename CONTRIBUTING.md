# Contributing

This is a solo-maintained repo of [Agent Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
shared across projects. It's kept on GitHub mainly so skills can be
installed with `gh skill install` or APM from anywhere, not as an open
contribution project — but issues and PRs are still welcome.

## Repo layout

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

Each skill lives in its own plugin. The plugin folder and the skill folder
both match the skill's `name` field (kebab-case).

## Adding or changing a skill

1. Follow [Add or change a skill](docs/add-a-skill.md).
2. Validate locally before pushing (same check CI runs):
   ```bash
   pip install yamllint
   yamllint .
   ```
   CI also checks that every `plugins/*/skills/*/SKILL.md` starts with a
   `---` frontmatter block containing `name` and `description`.

## Checklist before opening a PR

- No credentials, API keys, or tokens in the diff (see [SECURITY.md](SECURITY.md)).
- `SKILL.md` frontmatter is valid YAML with `name` and `description` set.
- The [README](README.md)'s "Skills in this repo" list is updated if you
  added, renamed, or removed a skill.
