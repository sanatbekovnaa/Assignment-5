# School Canteen Order Tracker (Variant 12)

A Python program that reads daily lunch orders from a CSV file, validates each line, tracks total portions across runs using JSON, logs invalid lines, and prints a daily summary.

## Files

- `assignment.py` — main program (rename `variant12.py` to `assignment.py` before submitting)
- `today.csv` — input file containing daily class orders (`dish,portions`)
- `totals.json` — cumulative portion totals for each dish across all runs
- `errors.txt` — invalid orders from the most recent run (overwritten each run)
- `history.txt` — log of accepted orders, rejected orders, and total portions per run (appended each run)

## How to Run

1. Make sure `today.csv` is in the same folder as `assignment.py`.
2. Run the script:

```bash
python assignment.py
