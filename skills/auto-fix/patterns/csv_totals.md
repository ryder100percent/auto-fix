# CSV totals by group (Python)

Adds up a number column in a CSV file, grouped by another column.

**Use it when:** a user wants totals, sums or a summary from a spreadsheet export.

**Run it:** save the code below as `csv_totals.py`, then:

```
python csv_totals.py sales.csv --group region --sum amount
```

**Tested with:** a normal file, an empty file, a file with headers but no rows, a missing column, a file that doesn't exist, blank cells, numbers like "$1,200.50", text in the number column, and Excel's byte-order mark. Each one gives the right totals or a clear message.

```python
"""Add up a number column in a CSV file, grouped by another column.

Usage:
    python csv_totals.py sales.csv --group region --sum amount

Handles the cases that usually break quick scripts: an empty file, a
missing column, blank cells, numbers written with commas or currency
signs ("$1,200.50"), and a byte-order mark from Excel exports.
"""

import argparse
import csv
import sys
from collections import defaultdict
from decimal import Decimal, InvalidOperation


def parse_number(text):
    cleaned = text.strip().replace(",", "").replace("$", "").replace("€", "").replace("£", "")
    if cleaned == "":
        return None
    return Decimal(cleaned)


def totals_by_group(rows, group_col, sum_col):
    totals = defaultdict(Decimal)
    skipped = []
    for line_no, row in enumerate(rows, start=2):
        try:
            value = parse_number(row.get(sum_col) or "")
        except InvalidOperation:
            skipped.append((line_no, row.get(sum_col)))
            continue
        if value is None:
            continue
        group = (row.get(group_col) or "").strip() or "(blank)"
        totals[group] += value
    return dict(totals), skipped


def main(argv=None):
    parser = argparse.ArgumentParser(description="Total a CSV column by group.")
    parser.add_argument("path")
    parser.add_argument("--group", required=True, help="column to group by")
    parser.add_argument("--sum", required=True, dest="sum_col", help="number column to add up")
    args = parser.parse_args(argv)

    try:
        with open(args.path, newline="", encoding="utf-8-sig") as f:
            reader = csv.DictReader(f)
            if not reader.fieldnames:
                print(f"{args.path} is empty.", file=sys.stderr)
                return 1
            missing = [c for c in (args.group, args.sum_col) if c not in reader.fieldnames]
            if missing:
                print(f"Column not found: {', '.join(missing)}. "
                      f"Columns in this file: {', '.join(reader.fieldnames)}", file=sys.stderr)
                return 1
            totals, skipped = totals_by_group(reader, args.group, args.sum_col)
    except FileNotFoundError:
        print(f"File not found: {args.path}", file=sys.stderr)
        return 1

    if not totals:
        print(f"No numbers found in the {args.sum_col} column.", file=sys.stderr)
    for group in sorted(totals):
        print(f"{group}\t{totals[group]}")
    for line_no, raw in skipped:
        print(f"Skipped line {line_no}: {raw!r} is not a number", file=sys.stderr)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```
