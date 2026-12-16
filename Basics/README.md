# Python Basics — a 5-Step Practice-First Path

From "what is a variable" to "clean a pile of messy registrations" — five topics, one running example (**Iron Gym**, a small-town gym), and a small real-world capstone at the end of every topic.

```
 01 Variables ──► 02 Operators ──► 03 Conditionals ──► 04 Loops ──► 05 Strings
  "what is it?"    "what can I      "which way do       "do it for    "clean the
                    do to it?"       I go?"              every one"    real-world mess"
```

## Curriculum

| # | Folder | What you'll learn | Capstone |
|---|---|---|---|
| 01 | [`01_variables_and_datatypes`](./01_variables_and_datatypes) | Every program starts here: what a variable really is, what kinds of values exist, and how to convert between them without crashing. | a membership receipt built from messy text inputs |
| 02 | [`02_operators`](./02_operators) | Arithmetic, comparison, logic, membership, identity and bitwise operators — with the handful of places where they quietly surprise you. | a fee calculator in whole paise with GST, discount, grace days and a capped late fine |
| 03 | [`03_conditionals`](./03_conditionals) | Turning yes/no answers into decisions — if/elif/else, guard clauses, truthiness, the ternary and `match`/`case` — with the focus on the one thing that causes real bugs: order. | the gate: one function, six rules, where the order of the checks is the priority |
| 04 | [`04_loops`](./04_loops) | Repeating work over collections and until conditions change — `for`, `range`, `enumerate`, `zip`, `while`, `break`/`continue`, `for … else` — and the accumulator patterns behind almost every loop. | a monthly attendance report: presence, percentage, longest streak, first absence, weekly counts and a badge |
| 05 | [`05_strings`](./05_strings) | Strings as immutable sequences — indexing, slicing, the cleaning toolbox, validation, escapes, characters as numbers — with a bias towards what real programs actually do: clean and validate messy text. | a member data cleaner: split, clean, validate, ID and mask four messy registrations — and report rejects with a reason |

Every folder has the same three notebooks:

| Notebook | Purpose |
|---|---|
| `01_<topic>.ipynb` | Learn it: a real problem first, one mental model, short sections, traps, a capstone, "Try it yourself", a quick reference and an interview corner |
| `02_practice.ipynb` | Re-practise it: 8-10 self-checking questions (`check()` shows ✅ or expected-vs-got) |
| `03_solutions.ipynb` | Compare: reference answers that pass the same checks |

## How to study a topic (about 2 hours)

1. **Run** the learning notebook top to bottom - predict each output before the cell runs.
2. Do the **Try it yourself** list, including the "break it on purpose" items.
3. **Duplicate** `02_practice.ipynb`, solve it cold, make every check green.
4. Open `03_solutions.ipynb` only to **compare**, then re-attempt anything you peeked at.
5. Commit with `day-NN: <topic> - notebooks done`, then tick `PROGRESS.md`.

**Revision rounds:** redo only the questions you got wrong on **Day+3**, **Day+7** and **Day+21**.

## Prerequisites

Python 3.10 or newer. No installs, no API keys, no `.env`.

```bash
python --version
jupyter notebook
```

## What you should be able to do after Basics

- Say what any value *is* (type, mutable or not) and what you're allowed to do to it.
- Explain why `19.99 * 100` isn't `1999`, and store money safely.
- Put decisions in the right order, and flatten nested `if`s.
- Choose between `for`, `while`, `enumerate`, `zip` — and know when a loop will silently skip items.
- Take messy text and return clean, validated data.

## Next

[`../Intermediate/06_lists/`](../Intermediate/06_lists) — collections: lists, tuples, sets and dictionaries.
