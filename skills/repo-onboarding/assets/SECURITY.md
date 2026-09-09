# Security Policy

{{CREDENTIALS_INTRO}}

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

{{REPORTING_SECTION}}
