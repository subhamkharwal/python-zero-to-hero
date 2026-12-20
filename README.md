# Python Zero to Hero in 14 Hours

A complete Python course for beginners. It starts with your very first line of code and goes all the way to classes, decorators, generators and real APIs. Every idea is explained with visuals, so you see how Python actually works, not just what to type.

Across the course you build one real project: an **expense tracker** that runs in the terminal. It starts as one line, `item = "Chai"`. By the last video it is 5 files and 236 lines, and it saves your expenses, sorts them, converts them with a live exchange rate, and keeps working when the internet is down.

This repository holds the finished app. Each video shows the app as it stands at that point, so you can type along from the first line.

- **Course playlist:** [Python Zero to Hero in 14 Hours](PLAYLIST_LINK)
- **Start here:** [Chapter 0: Introduction](INTRO_VIDEO_LINK)
- **Teacher:** Subham, Senior Forward Deployed Engineer with 13.5+ years of experience ([Ease with Data](CHANNEL_LINK))

---

## What the app does

```text
add, summary, category, convert, save, quit: add
Item: Dosa
Amount: 90
Category: food
Dosa      ₹90.00  Food
Item: done
```

| Menu word | What it does |
|---|---|
| `add` | Adds expenses one by one (item, amount, category) until you type `done`. Warns you when you get close to your budget or go over it. |
| `summary` | Prints the receipt: every expense, the total, the total in US dollars, the biggest and average expense, the top 3, the total per category, and the monthly bills. |
| `category` | Lists the expenses in one category, such as `Food`. |
| `convert` | Converts the total into another currency (`USD`, `EUR` and so on) at a live exchange rate. |
| `save` | Saves every expense to `data/expenses.json` and exports a table to `exports/expenses.csv` that you can open in Excel. |
| `quit` | Ends the app. Type `save` first, or this session's expenses are lost. |

When the internet is down, `convert` uses the last rate it saved instead of crashing. If it has never saved a rate for that currency, it says so and carries on.

---

## Run it in your browser (no install)

The course uses **GitHub Codespaces**: a full code editor in your browser, free within GitHub's monthly hours.

1. On this repository's page, click the green **Code** button, open the **Codespaces** tab, and click **Create codespace on main**.
2. In the terminal, run:

```bash
cd expense-tracker
python -m venv .venv
source .venv/bin/activate
pip install -r ../requirements.txt
python main.py
```

### Run it on your own computer

You need **Python 3.10 or newer**. Clone the repository, then run the same commands as above. On Windows, activate the environment with `.venv\Scripts\activate` instead of `source .venv/bin/activate`.

---

## What is in this repository

```text
python-zero-to-hero/
├── README.md
├── requirements.txt          # one package: requests
└── expense-tracker/
    ├── main.py               # the menu loop: what the user sees (79 lines)
    ├── tracker.py            # the Tracker class: expenses, budget, save, load, export (86 lines)
    ├── models.py             # Expense and RecurringExpense, the inheritance example (20 lines)
    ├── rates.py              # the live exchange rate, with a timeout and a saved fallback (44 lines)
    ├── utils.py              # the log_call decorator (7 lines)
    ├── data/                 # the app writes expenses.json and last_rate.json here
    └── exports/              # the app writes expenses.csv here
```

Keep the `data/` and `exports/` folders, even when they are empty: the app writes its files into them.

### The two web services

| Service | Used for | Key needed? |
|---|---|---|
| [Frankfurter](https://frankfurter.dev) (`api.frankfurter.dev`) | Live exchange rates from rupees | No |
| [httpbin](https://httpbin.org) (`httpbin.org/post`) | A test server that receives the monthly summary | No. The app sends `TRACKER_API_KEY` as a header to practise API keys; any value works. |

To set the key, for example:

```bash
export TRACKER_API_KEY="my-test-key"
```

---

## The course, video by video

Watch in order: every video builds on the one before it. Each one follows the same steps. You meet a real problem in the app, see the idea as a picture, try it in a small `try.py` file, and only then add it to the app. Every video ends with an interview question, the app so far, and a practice question whose answer opens the next video.

### Module 1: The basics

| # | Video | Length | What it adds to the app |
|---|---|---|---|
| 00 | Start Here: Introduction | ~2 min | A first look at the course and the app |
| 01 | How Python runs, and variables | 13:03 | Store and print one expense |
| 02 | Data types and type conversion | 13:42 | Read an amount typed by the user |
| 03 | Strings | 13:53 | Print a clean receipt line |
| 04 | Operators and conditions | 14:28 | Over-budget warning |

### Module 2: Loops and collections

| # | Video | Length | What it adds to the app |
|---|---|---|---|
| 05A | Loops: for | 24:35 | Keep taking expenses, with a running total |
| 05B | Loops: while | 17:10 | |
| 06A | Lists: reading | 28:40 | Remember every expense |
| 06B | Lists: changing | 26:46 | |
| 07A | Tuples | 27:35 | Fixed categories |
| 07B | Sets | 21:33 | The categories you used |
| 08A | Dictionaries, part 1 | 30:19 | One expense becomes a record |
| 08B | Dictionaries, part 2 | 20:26 | |
| 09A | Comprehensions, part 1 | 21:38 | Filter by category |
| 09B | Comprehensions, part 2 | 21:18 | |

### Module 3: Functions

| # | Video | Length | What it adds to the app |
|---|---|---|---|
| 10A | Functions, part 1 | 24:22 | Named jobs, and a first `get_rate()` |
| 10B | Functions, part 2 | 24:53 | |
| 11A | Lambda, map, filter and sorted, part 1 | 20:00 | The top 3 biggest expenses |
| 11B | Lambda, map, filter and sorted, part 2 | 17:43 | |
| 12A | Modules, pip and virtual environments, part 1 | 19:38 | Split into files; a date on every expense |
| 12B | Modules, pip and virtual environments, part 2 | 19:28 | |

### Module 4: Real-world Python

| # | Video | Length | What it adds to the app |
|---|---|---|---|
| 13A | Errors and try/except, part 1 | 24:11 | Bad input no longer crashes the app |
| 13B | Errors and try/except, part 2 | 18:38 | |
| 14A | Files: text | 31:12 | Save and load expenses |
| 14B | Files: JSON and CSV | 21:46 | Save as JSON, export to CSV |
| 15A | Classes and objects, part 1 | 26:58 | `Expense` and `Tracker` classes |
| 15B | Classes and objects, part 2 | 20:22 | |
| 16A | Methods and attributes, part 1 | 22:40 | Functions become methods; a protected budget |
| 16B | Methods and attributes, part 2 | 24:44 | |
| 17A | Inheritance, part 1 | 21:37 | Recurring expenses, like the monthly milk bill |
| 17B | Inheritance, part 2 | 17:48 | |
| 18A | Decorators and generators, part 1 | 22:34 | Log every call; hand out expenses one at a time |
| 18B | Decorators and generators, part 2 | 17:06 | |

### Module 5: APIs

| # | Video | Length | What it adds to the app |
|---|---|---|---|
| 19A | What an API is, and the first GET request | 17:04 | A real exchange rate from the internet |
| 19B | When the answer is not OK | 13:05 | Check the status code before using the answer |
| 20A | JSON, POST, keys and failures, part 1 | 20:28 | API key, timeout, and a saved fallback rate |
| 20B | JSON, POST, keys and failures, part 2 | 20:33 | |

### Capstone

| # | Video | Length | What it adds to the app |
|---|---|---|---|
| 21A | Capstone: one menu | 25:41 | The menu loop that runs the whole app |
| 21B | Capstone: one word through every layer | 18:14 | A full month through the app, and where to go next |

For a topic split into two videos, an empty last column means the step is shared with the video above it: together, the two parts add it to the app.

---

## Homework: grow the app yourself

The last video ends with three ideas, with no answers given. Build them your way:

1. **A budget per category.** Keep a dictionary of limits in the `Tracker`, such as `Food: 600`, and warn when one category goes over its limit.
2. **Search by date.** Add a menu word, `date`, that asks for a day like `2026-12-19` and lists that day's expenses.
3. **A simple chart.** For each category, print one line with a bar of `#` signs: one `#` for every 50 rupees.

And one small extra: make `quit` save for you.

## Where to go next

- **Tests** with `pytest`, so a change in one file can never quietly break another.
- **A real database** with `sqlite3`, instead of a JSON file.
- **A web page or web API** with Flask or FastAPI, instead of the terminal.
- **Type hints and dataclasses**, to make classes like `Expense` shorter and clearer.

---

## License

LICENSE_TO_CHOOSE
