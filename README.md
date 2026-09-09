# agent-skills

Shared [Agent Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
for AI coding agents (GitHub Copilot, Claude Code, and others that support
the `SKILL.md` convention). One folder per skill under `skills/`.

## Installing a skill

```bash
# Install a specific skill globally (available in every project)
gh skill install jespervb7/agent-skills repo-onboarding --scope user

# Install everything in this repo
gh skill install jespervb7/agent-skills --all --scope user

# Preview a skill's contents before installing it
gh skill preview jespervb7/agent-skills repo-onboarding
```

By default `gh skill install` targets GitHub Copilot; pass
`--agent claude-code` (or another supported agent) to install for a
different tool.

Pull updates later with:

```bash
gh skill update
```

## Skills in this repo

- [`repo-onboarding`](skills/repo-onboarding/SKILL.md) — scans a repo and
  sets up standard GitHub scaffolding (README, LICENSE, CONTRIBUTING,
  CODE_OF_CONDUCT, SECURITY.md, issue/PR templates, CODEOWNERS,
  Dependabot, `.gitignore`/`.gitattributes`/`.editorconfig`, AI assistant
  instructions, and language tooling for supported stacks). Always asks
  clarifying questions before creating anything.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how skills in this repo are
structured and how to add a new one. See [SECURITY.md](SECURITY.md) for
the security policy and [LICENSE](LICENSE) for licensing.
