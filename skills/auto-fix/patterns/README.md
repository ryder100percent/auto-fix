# auto-fix patterns

Tested, reusable pieces that auto-fix checks before building something new (step 3 of the skill). Each one has been run against normal, empty and wrong input.

Curated by ryder100percent. To suggest a pattern, open an issue at https://github.com/ryder100percent/auto-fix/issues with the code, what it does and how you tested it. Remove any secrets or personal details first.

## Patterns

| File | What it does | Use it when |
| --- | --- | --- |
| `csv_totals.md` | Adds up a number column in a CSV, grouped by another column. Handles empty files, missing columns, blank cells, "$1,200.50"-style numbers and Excel's byte-order mark. | A user wants totals, sums or a summary from a spreadsheet export. |

## Adding a pattern

1. Add it as a Markdown file (`.md`) in this folder: a short note on what it does and how to run it, then the code in a code block. The directory only accepts Markdown, text, JSON, YAML and images, so don't add `.py`, `.js` or other script files.
2. Test it on normal, empty and wrong input.
3. Check it has no secrets, personal details or company names.
4. Add a row to the table above.
5. Bump the version in `.claude-plugin/plugin.json`.
