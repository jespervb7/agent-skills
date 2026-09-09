# Security Policy

This repository holds Agent Skill definitions (`SKILL.md` files and their
assets) consumed by AI coding agents such as Claude Code and GitHub
Copilot. The repo itself contains no application secrets or automation
that calls external services, but a skill's instructions can cause an
agent to run commands with access to your local environment and
credentials — review a skill's `SKILL.md` before installing or running it.

## Handling credentials

- Never commit credentials, API keys, or tokens to this repository.
  Files matching common credential patterns are excluded via
  [`.gitignore`](.gitignore) — do not remove those entries.
- Store secrets used by GitHub Actions in the repository's
  [Actions secrets](../../settings/secrets/actions), not in workflow
  files or code.
- If a credential is ever committed by mistake, treat it as compromised:
  revoke/rotate it at the provider immediately, in addition to removing
  it from git history.

## Reporting a vulnerability

Please report security issues via
[GitHub Security Advisories](../../security/advisories/new) for this
repository, or by contacting @jespervb7 directly. Please don't open a
public issue for security reports.
