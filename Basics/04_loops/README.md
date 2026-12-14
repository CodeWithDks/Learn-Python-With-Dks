# 04 — Loops

Repeating work over collections and until conditions change — `for`, `range`, `enumerate`, `zip`, `while`, `break`/`continue`, `for … else` — and the accumulator patterns behind almost every loop.

## Notebooks

| # | Notebook | What it covers |
|---|---|---|
| 1 | [`01_loops.ipynb`](./01_loops.ipynb) | Iterating items not indexes, `range` and the exclusive stop, `enumerate`/`zip` (and silent truncation), `while` with a guaranteed exit, `for … else`, accumulator patterns, nested loops, the modify-while-iterating trap; capstone: a monthly attendance report |
| 2 | [`02_practice.ipynb`](./02_practice.ipynb) | 10 self-checking exercises (sum, vowels, streaks, first expired, tables, FizzBuzz, primes, PIN retries, pyramid, zip) |
| 3 | [`03_solutions.ipynb`](./03_solutions.ipynb) | Reference answers that pass the same checks |

## Why this order

Loops come after conditionals because a loop is only useful with a decision inside it (`if … break`, `continue`, `while condition`). They come before strings and lists because a string *is* something you loop over — and the next notebook builds its cleaning pipeline on `for`.

## The running example

Everything in Python Basics builds one small system: **Iron Gym** - a front desk, a fee list, a gate and an attendance sheet. This folder's capstone: **a monthly attendance report: presence, percentage, longest streak, first absence, weekly counts and a badge**.

## Prerequisites

Python 3.10 or newer (`match`/`case` appears in the Conditionals notebook). No installs, no API keys.

```bash
python --version
jupyter notebook
```

## Running

Open `01_*.ipynb` and run cells top to bottom - each notebook is self-contained. Then do `02_practice.ipynb` (self-checking), and only then peek at `03_solutions.ipynb`.

> Your earlier `theory.py` and `practice/` files in this folder are untouched - the notebooks are the upgraded, practice-first version of the same topic.

## What you should be able to do after this folder

- Choose `for`, `while`, `enumerate` or `zip` for a given problem and say why.
- Predict `range(2, 20, 5)` and `range(5, 0, -1)` without running them.
- Write the counter, total, best-so-far and streak patterns from memory.
- Explain what `else` on a loop means and use it for a search.
- Explain why removing from a list while looping over it skips items — and fix it.

## Next

[`05_strings/`](../05_strings) — cleaning the messy text every real program receives.
