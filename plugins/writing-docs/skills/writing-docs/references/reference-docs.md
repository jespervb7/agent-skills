# Reference and code docs

## Docstrings

Give every public function, class and module a full docstring: summary, arguments, returns and errors. Use the format the codebase already uses. In Python, default to Google style.

Every line must add something the name and type do not show, such as units, allowed values, defaults with a reason, side effects, or when an error occurs. "date: The date" adds nothing; "date: Day to load, in store local time" does. Leave out Returns or Raises when there is nothing to return or raise.

## Comments

Explain why, not what. Comment on surprises: workarounds, ordering that matters, and limits set by other systems.

## Reference pages

Start with an introduction that says what the page lists and where the values are set, with a link to that file. Use one table per group of items that share columns, such as settings, table columns or measures. Include the unit, default and allowed values where they apply. Generate the page from code when the project has tooling for it, because handwritten copies go stale.

## Example

```python
def load_day(date, force=False):
    """Load one day of sales into the lakehouse.

    Args:
        date: Day to load, in store local time.
        force: Replace the day if it is already loaded.

    Returns:
        Number of rows loaded, excluding the header.

    Raises:
        InvalidFile: If any row fails validation. Nothing is loaded.
    """
    # Replace, never append: reruns doubled totals.
    delete_day(date)
    insert_day(date)
```
