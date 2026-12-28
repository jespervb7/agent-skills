# agent-skills

Shared [Agent Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
for AI coding agents (GitHub Copilot, Claude Code, and others that support
the `SKILL.md` convention). There are two ways to install them:

- [APM](#installing-with-apm) adds a skill to one project, including any
  rules that apply to certain paths
- [`gh skill`](#installing-with-gh-skill) installs only the skill, for
  every project on your machine

## Installing with gh skill

```bash
# Install a specific skill globally (available in every project)
gh skill install jespervb7/agent-skills plugins/repo-onboarding/skills/repo-onboarding --scope user

# Install everything in this repo
gh skill install jespervb7/agent-skills --all --scope user

# Preview a skill's contents before installing it
gh skill preview jespervb7/agent-skills plugins/repo-onboarding/skills/repo-onboarding
```

By default `gh skill install` targets GitHub Copilot; pass
`--agent claude-code` (or another supported agent) to install for a
different tool.

Pull updates later with:

```bash
gh skill update
```

## Installing with APM

[APM](https://microsoft.github.io/apm/) records in a project which skills
it uses, so everyone who clones it gets the same ones.

1. Install APM, once per machine:

   ```powershell
   winget install --id Microsoft.APM --exact --source winget
   ```

2. Register this marketplace, once per machine:

   ```powershell
   apm marketplace add Jespervb7/agent-skills --name jespervb7-skills
   ```

3. Install a plugin from the root of the project that needs it. Use
   `claude`, `copilot` or `claude,copilot` as the target:

   ```powershell
   apm install writing-docs@jespervb7-skills --target copilot
   ```

4. Commit `apm.yml` and `apm.lock.yaml` in that project.

If Git reports `Filename too long` on Windows, run
`git config core.longpaths true` or use a shorter folder path.

## Skills in this repo

- [`repo-onboarding`](plugins/repo-onboarding/skills/repo-onboarding/SKILL.md) — scans a repo and
  sets up standard GitHub scaffolding (README, LICENSE, CONTRIBUTING,
  CODE_OF_CONDUCT, SECURITY.md, issue/PR templates, CODEOWNERS,
  Dependabot, `.gitignore`/`.gitattributes`/`.editorconfig`, AI assistant
  instructions, and language tooling for supported stacks). Always asks
  clarifying questions before creating anything.
- [`writing-docs`](plugins/writing-docs/skills/writing-docs/SKILL.md) —
  writes and edits documentation in my style, including everything in
  `docs/` folders.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how skills in this repo are
structured, and [Add or change a skill](docs/add-a-skill.md) for how to
add a new one. See [SECURITY.md](SECURITY.md) for
the security policy and [LICENSE](LICENSE) for licensing.
