# 05 — Strings

Strings as immutable sequences — indexing, slicing, the cleaning toolbox, validation, escapes, characters as numbers — with a bias towards what real programs actually do: clean and validate messy text.

## Notebooks

| # | Notebook | What it covers |
|---|---|---|
| 1 | [`01_strings.ipynb`](./01_strings.ipynb) | The slicing ruler and `[::-1]`, immutability and the forgotten return value, methods grouped by purpose, `isdigit`/`isalpha` validation, escapes and raw strings, `ord`/`chr` and a from-scratch Caesar cipher, `join` vs `+=`; capstone: a member data cleaner that validates, masks and rejects |
| 2 | [`02_practice.ipynb`](./02_practice.ipynb) | 12 self-checking exercises (the first 10 are new; Q11-12 are your own earlier problems as functions: character extractor, middle-character finder) |
| 3 | [`03_solutions.ipynb`](./03_solutions.ipynb) | Reference answers that pass the same checks |

## Why this order

Strings come last in Basics because they combine everything before them: **types** (a string is a sequence), **operators** (`in`, `+`, `*`, comparison), **conditionals** (validation rules) and **loops** (walking characters). It also leads naturally into lists, which share the exact same indexing and slicing.

## The running example

Everything in Python Basics builds one small system: **Iron Gym** - a front desk, a fee list, a gate and an attendance sheet. This folder's capstone: **a member data cleaner: split, clean, validate, ID and mask four messy registrations — and report rejects with a reason**.

## Prerequisites

Python 3.10 or newer (`match`/`case` appears in the Conditionals notebook). No installs, no API keys.

```bash
python --version
jupyter notebook
```

## Running

Open `01_*.ipynb` and run cells top to bottom - each notebook is self-contained. Then do `02_practice.ipynb` (self-checking), and only then peek at `03_solutions.ipynb`.

## Your original work → where it lives now

Nothing you wrote is lost: every problem from your original files is now a self-checking question (or part of a section) in these notebooks.

| Original file | Now lives in |
|---|---|
| `Basics/05_Strings_Indexing_Slicing/theory.py` | Indexing/slicing is section 1, methods are sections 2-3 (plus step slicing and `[::-1]`, which the README promised but the theory didn't show) |
| `Basics/05_Strings_Indexing_Slicing/practice_questions/character-extractor.py` | Practice **Q11** `first_and_last_char` |
| `Basics/05_Strings_Indexing_Slicing/practice_questions/middle-character-finder.py` | Practice **Q12** `middle_characters` |

Safe to delete once these notebooks are merged:

```bash
git rm -r "Basics/05_Strings_Indexing_Slicing"
```

## What you should be able to do after this folder

- Slice any piece of a string — first N, last N, every other character, reversed — without trial and error.
- Explain why `name.strip()` alone changes nothing, and fix it.
- Pick the right method for trimming, case, splitting, joining, finding and padding from memory.
- Validate before converting, using the `is…()` family and `partition`/`count`.
- Say why `"".join(parts)` beats `+=` in a loop.

## Next

[`intermediate/06_lists/`](../../Intermediate/06_lists) — collections of everything you just learned. *(Basics complete — see `PROGRESS.md`.)*
