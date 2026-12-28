# Design doc

Keep one living document per system and update it in place. It describes the system as it is now; Git keeps the history.

Start with an introduction under the title: which system this is, and what it is for. Then these sections:

- Overview: what the system does and how data or requests flow through it
- Components: what each part is responsible for
- Key decisions: what was chosen, why, and which alternative was rejected
- Open questions: what is undecided or unexplained

When a decision changes, rewrite its entry. Mention the old choice only if someone might try it again. When an open question is answered, move the answer to the section it belongs in.

Add a diagram when the flow has branches or more than about four parts.

## Example

```markdown
# Sales loading design

How daily store sales get from CSV files into the lakehouse. Read this before changing [the loader](../README.md).

## Overview
CSV files -> validation -> lakehouse -> reports

## Components
- Validator: checks each file against the schema
- Loader: replaces one day per run

## Key decisions
- Reject whole files, because partial loads gave wrong daily totals. Skipping bad rows was rejected: totals stay wrong without anyone noticing.

## Open questions
- How long do we keep rejected files?
```
