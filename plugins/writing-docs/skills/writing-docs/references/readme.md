# README

Start with an introduction under the title: what the project is, in a sentence or two. Then these sections, in this order. Drop the ones with nothing to say.

- Purpose: what it is responsible for, and why it works that way
- Prerequisites: tools and access a teammate may not have yet
- Usage: the shortest path from clone to a working run
- Troubleshooting: failures that have really happened, with the fix
- Owner: the person or team to ask

When a section outgrows about a screen, move it to its own page and link to it.

## Example

```markdown
# sales-loader

A daily job that loads store sales into the lakehouse. The sales reports depend on it.

## Purpose
- Loads one CSV per store before 07:00, when the reports refresh
- Rejects a file with any invalid row, because partial days gave wrong totals

## Prerequisites
- [uv](https://docs.astral.sh/uv/)
- Read access to the source folder

## Usage
1. Install: `uv sync`
2. Run: `uv run load --date 2026-01-31`

## Troubleshooting
- File rejected: follow [Reload a failed day](docs/reload-a-failed-day.md)

## Owner
- Data team
```
