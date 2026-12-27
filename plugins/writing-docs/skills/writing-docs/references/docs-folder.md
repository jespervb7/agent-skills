# Files in a docs/ folder

The shared style and the document type rules apply to every page here. First find out whether a site generator publishes the folder, because that decides which syntax renders.

Look in the repository root and next to the `docs/` folder:

- `zensical.toml`: Zensical
- `mkdocs.yml`: Zensical or MkDocs. Zensical also reads this file, so check the dependencies or CI to see which one runs.
- Another generator's config: follow that generator and the syntax existing pages use
- None: plain Markdown

Do not add a site generator, or its syntax, to a folder that does not use one.

## Any docs folder

- Look at neighbouring pages first, and match their file naming and folder layout.
- Give each page one topic and one H1.
- Link to other pages with relative paths to the `.md` file, so links work on the Git host as well as on a site.
- Link to a section with its anchor: `[Publish](add-a-skill.md#publish)`. When you rename a heading, update the links to it.
- When you add, rename or remove a page, update the links to it and any index page that lists it.

## Plain Markdown

Use only what the Git host renders. `!!! note` blocks and `=== "Tab"` show up as raw text here. Write a warning as a normal sentence before the step it concerns.

## Zensical and MkDocs

- Navigation: if the config has an explicit `nav`, add, rename or remove the page there too. Without `nav`, the folder structure creates the navigation, so leave it that way.
- Files outside the docs folder, such as source code: link to them with their full repository URL. They are not part of the site, so a relative link breaks there.
- Extensions: use admonitions, tabs or Mermaid only if the config enables them or existing pages already use them. Otherwise ask before changing the config.
- Admonitions: keep them for things that cause damage or lost time if missed, at most one or two per page. The body is indented four spaces:

  ```markdown
  !!! warning "Replaces the loaded day"
      `--force` deletes the day before loading it again.
  ```

- Tabs: use them only for real alternatives, such as Windows and Linux commands.
- Front matter: add `title`, `description` or `icon` only when neighbouring pages have them.
- Check: run the project's own docs build if it has one. Otherwise run `zensical build --strict` or `mkdocs build --strict`, whichever the project uses; it fails on broken links. If the tool is not available, say that the build was not checked.
