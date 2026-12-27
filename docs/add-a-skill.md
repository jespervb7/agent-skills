# Add or change a skill

How to get a new or updated skill into the [APM](https://microsoft.github.io/apm/) marketplace in this repository. For skills installed with `gh skill`, see [CONTRIBUTING](../CONTRIBUTING.md). Both tasks end with the same [Publish](#publish) steps, because other repositories only see what is in the generated catalogs.

## Add a skill

1. Create the plugin folder. Give the skill folder the same name as `name:` in `SKILL.md`, because APM requires them to match.

   ```text
   plugins/<name>/
     apm.yml
     plugin.json
     skills/<name>/SKILL.md
     .apm/instructions/<name>.instructions.md   (optional)
   ```

2. Copy `apm.yml` and `plugin.json` from [writing-docs](../plugins/writing-docs), then change the name, version and description.
3. Write `SKILL.md`, following [Keep skills portable](#keep-skills-portable).
4. Add an instructions file only if the skill must apply to certain paths, like [the one in writing-docs](../plugins/writing-docs/.apm/instructions/writing-docs.instructions.md).
   Agents choose skills by their description, and a path rule makes that choice more reliable. Only [APM](https://microsoft.github.io/apm/) installs these rules.
5. Add the plugin under `marketplace.packages` in the [root apm.yml](../apm.yml), with the same version.
6. Add its folder under `devDependencies` in the same file, so you can [use it in this repository](#use-the-skills-in-this-repository).
7. Continue with [Publish](#publish).

## Change a skill

1. Edit the skill, following [Keep skills portable](#keep-skills-portable).
2. Raise the version in the plugin's `apm.yml` and `plugin.json`, and in the [root apm.yml](../apm.yml).
   [Publish](#publish) fails if they differ.
3. Continue with [Publish](#publish).

## Use the skills in this repository

1. [Install APM](https://microsoft.github.io/apm/getting-started/installation/).
2. Run `apm install`.
   It copies the skills under `devDependencies` in the [root apm.yml](../apm.yml) to the folders Claude and Copilot read.
3. Run it again after changing a skill, because agents read the copies.

The copies are ignored by Git, so that each skill exists only once in the repository. Every new clone needs its own `apm install`.

## Publish

1. Run `apm pack`.
   It generates the [Claude](../.claude-plugin/marketplace.json) and [Copilot](../.github/plugin/marketplace.json) catalogs, so never edit those by hand.
2. Run `apm pack --check-versions --check-clean --dry-run`.
   It fails if versions differ or a catalog is out of date.
3. Commit everything, including the catalogs, and push.
   APM reads the marketplace from Git, not from your working folder.

## Keep skills portable

- Use only `name` and `description` in the `SKILL.md` frontmatter, because other fields may work in one tool only.
- Keep the description under 1024 characters, the limit for skill descriptions.
- Describe actions, such as "search the source", instead of naming one tool's features.
- Leave out credentials and confidential work details.
