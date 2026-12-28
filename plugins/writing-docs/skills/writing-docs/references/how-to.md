# How-to and runbook

- Title the page with the task: "Reload a failed day", not "Reloading".
- Under the title, say in a sentence or two what the task achieves and when to do it. Then list prerequisites if there are any, then the steps.
- Group the steps under `##` headings. When two tasks share steps, put those steps under one heading and link to it from both.
- Document one route: the way we do it. Mention an alternative only to say why we do not use it.
- When the official docs already describe the steps, link to them and add only what we do differently.
- Give each step one action. Follow it with the reason when a reader might skip the step, reorder it or do it another way.
- Write commands so they can be copied, with placeholders in angle brackets: `<date>`.
- Put a warning before the step it concerns, never after.
- Include only pitfalls that have really happened, taken from the user, an issue, an incident or the Git history. Leave out hypothetical ones.
- For a runbook, start with the symptom or alert that brings someone here. End with how to confirm it is fixed and how to undo it.

## Example: our own process

```markdown
# Reload a failed day

Replaces one day of sales after its file was rejected. Use this when the load job reports a failed date.

## Fix and reload

1. Find the failed date in `load_errors`.
   Start here, because the job stops at the first bad file and later days may be missing too.
2. Fix the source file, not the loaded table.
   The next reload would overwrite the table.
3. Run `uv run load --date <date> --force`.
   `--force` replaces the day instead of adding to it.

The [design doc](sales-loading-design.md#key-decisions) explains why the job rejects whole files.
```

## Example: a vendor's tool

The reasons and exception below are illustrative. Use the real ones, and ask when you do not know them.

```markdown
# Give someone access to a report

Grants read access to one Power BI report. Use this for people outside the project team.

## Our choice
- We grant access per item, not per workspace, because our workspaces mix reports for different audiences
- This goes against [Microsoft's advice](https://learn.microsoft.com/power-bi/guidance/powerbi-implementation-planning-security-report-consumer-planning#strategy-for-read-only-consumers) to use apps or workspace roles first, which are easier to maintain
- Exception: project team members get a workspace role, because they need every report

## Grant access
1. Follow [Share a report](https://learn.microsoft.com/power-bi/collaborate-share/service-share-dashboards), and share with a security group instead of individual people.
   One group change then covers everyone who joins or leaves.
```
