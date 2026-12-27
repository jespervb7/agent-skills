---
name: writing-docs
description: House style for documentation. Use when writing, editing, restructuring or reviewing any documentation, including every Markdown file in a docs/ folder (with or without Zensical or another site generator), READMEs, setup guides, how-tos, runbooks, design and architecture docs, reference pages, docstrings and code comments. Use it for small edits too, and when documentation is only one part of a larger coding task.
---

# Writing docs

Write for developers on the team and for the author a year from now. They know the stack. They do not know why something was done.

Write in English, whatever language the request is in.

## Workflow

1. Read the code, config or existing page the document describes. Take commands, names and defaults from there.
2. Pick the document type and read its reference:
   - README or setup guide: [references/readme.md](references/readme.md)
   - How-to or runbook: [references/how-to.md](references/how-to.md)
   - Design or architecture doc: [references/design-doc.md](references/design-doc.md)
   - Reference page, docstring or code comment: [references/reference-docs.md](references/reference-docs.md)
3. If the file is in a `docs/` folder, also read [references/docs-folder.md](references/docs-folder.md).
4. Write, then cut: remove each line whose loss would not make a reader ask a question or make a mistake.

A page that fits none of the types uses the shared style below. A page that mixes types is usually two pages.

## Shared style

**Give the why.** Say why for anything a reader might question, work around or undo. Put the reason next to the fact it explains: "Rejects a file with any invalid row, because partial days gave wrong totals."

Never invent a reason. When the code, history or user does not supply one, ask. If you cannot ask, add it under an "Open questions" heading, or tell the user what is missing.

**Link to official documentation first.** The official docs explain how a tool works; ours explain how we use it. Link to the exact section, not the product's homepage, and write only what that page cannot know. Open the link to confirm it covers the point. If you cannot open it, tell the user which links are unchecked.

**State our choice.** Where a tool offers several ways to do something, say which one we use, why, and when to deviate: "We grant Power BI access per item, not per workspace, because ...". If the choice, the reason or the exceptions are unknown, treat them like any missing reason and ask.

**Flag deviations.** When our choice goes against the vendor's recommendation, say so, link to the recommendation and give our reason. Otherwise someone will "fix" it later. Check what the vendor recommends before writing that a choice follows or breaks it.

**Open with an introduction.** Every document has one to three plain sentences between the `#` title and the first `##` heading. Say what the page covers and when a reader needs it. Never put a `##` directly under the title. Keep the details for the sections, so the introduction does not repeat them.

**Link everything you refer to.** When you mention another page, a section, a file in the repository, or an external tool, link to it. Link the first mention in each section, and leave code blocks alone.
- Link to a section by its heading: `[Publish](#publish)`.
- Never write "see step 4" or "see above". Markdown cannot link to a numbered step, and the number changes when steps move. Give the steps their own heading and link to that.
- Check that each target exists, including the heading anchor.

**Keep it short.** State each fact once, in the place a reader would look first, and link to it from elsewhere. Leave out closing summaries, and anything the code or a command's own output already shows.

**Structure plainly.**
- Use the fixed sections of the document type, and drop a section that has nothing to say.
- Write terse bullets, one fact each, without nesting.
- Number steps only when their order matters.
- Use a table only to compare items across the same columns.
- Put commands, paths and identifiers in code formatting. Use no emojis, and no bold for decoration.

**Stay factual.** Describe what it does, with numbers where they exist. "Loads 2 million rows in 4 minutes" replaces "fast and robust".

## Editing existing docs

- Change what the request needs and bring the parts you touch into this style. Leave the rest, and mention larger problems to the user.
- Where an established convention in the repository conflicts with this style, follow the repository, so its pages stay consistent. English and never inventing reasons still apply.
- Keep headings that other pages link to, or update those links as well.
