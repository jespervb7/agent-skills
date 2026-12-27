# Contributing

This is a solo-maintained repo of [Agent Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
shared across projects. It's kept on GitHub mainly so skills can be
installed with `gh skill install` from anywhere, not as an open
contribution project — but issues and PRs are still welcome.

## Repo layout

```
skills/
  <skill-name>/
    SKILL.md        # required: YAML frontmatter (name, description) + instructions
    assets/         # optional: templates/files the skill reads and writes out
plugins/
  <plugin-name>/    # installable with APM, see docs/add-a-skill.md
apm.yml             # lists the plugins; `apm pack` generates the marketplace.json files
```

Each skill lives in its own folder, named to match the skill's `name`
field (kebab-case). The steps below are for `skills/`. For an APM plugin,
follow [Add or change a skill](docs/add-a-skill.md).

## Adding or changing a skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter:
   ```yaml
   ---
   name: <skill-name>
   description: <one paragraph — what it does and when an agent should invoke it>
   ---
   ```
   The `description` is what triggers the skill, so be specific about
   the situations it applies to.
2. Add any supporting templates/files under `skills/<skill-name>/assets/`.
3. Validate locally before pushing (same checks CI runs):
   ```bash
   pip install pyyaml yamllint
   yamllint .
   ```
   and confirm every `skills/*/SKILL.md` still starts with a `---`
   frontmatter block containing `name` and `description`.

## Checklist before opening a PR

- No credentials, API keys, or tokens in the diff (see [SECURITY.md](SECURITY.md)).
- `SKILL.md` frontmatter is valid YAML with `name` and `description` set.
- The [README](README.md)'s "Skills in this repo" list is updated if you
  added, renamed, or removed a skill.
