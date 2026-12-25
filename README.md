# Personal Expense Tracker

A C++ console program that saves expenses between sessions and totals the entries for a date. The entire program fits in [one source file](Expence%20tracker/expense_tracker.cpp).

## Try a daily report

From the repository root, compile the source with a C++ compiler. Run the program in a fresh directory to keep your entries separate from the sample file.

```sh
g++ -std=c++17 "Expence tracker/expense_tracker.cpp" -o tracker
./tracker
```

On Windows, run `tracker.exe`. Choose **1** twice to enter the following two records, then choose **2** and enter `15-08-2026`.

| Category | Amount | Date |
| --- | ---: | --- |
| Metro | 30 | 15-08-2026 |
| Lunch | 85 | 15-08-2026 |

With just those records, the report should show **Rs. 115.00**. Exit with **3**, reopen the program in the same directory and check the date again.

## How it stores entries

Each line of `expenses.txt` contains a category, amount and date separated by spaces. Use single-word categories so the reader can parse them on restart. Dates are matched as text in `DD-MM-YYYY` format. The fixed array holds 100 records. Keep files below that limit because the loader does not check capacity before reading the next record.
