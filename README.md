# Personal Finance Tracker

A personal finance management application built with **Python 3**, **SQLite**, and a built-in **HTTP web interface**. It allows users to record, delete, and organize income and expenses into normalized categories, set monthly category budgets with overspend warnings, import records from CSV files, search and filter entries, and visualize category spending via both an interactive web dashboard and terminal ASCII bar charts.

---

## Features

- **Web Dashboard & CLI Modes:** Manage finances through a browser-based UI (`http://127.0.0.1:8000`) powered by Python's built-in `http.server` or switch to an interactive command-line menu (`--cli`).
- **Add & Delete Transactions:** Log income or expense entries with automatic category creation, date handling, real-time monthly budget overspend alerts, and one-click transaction deletion from the web dashboard.
- **List & Filter Transactions:** View all records in a formatted table or filter by transaction type, category name, date range, and partial description keywords (`LIKE`).
- **Financial Summary:** Calculate total income, total expenses, and net balance using SQL `SUM` and `GROUP BY` queries.
- **Category Management:** View saved categories and merge duplicate categories safely using foreign key updates.
- **Monthly Category Budgets:** Set spending limits per expense category and receive immediate warnings when a transaction pushes spending over budget.
- **CSV Bulk Import:** Import multiple transactions from external `.csv` files with data validation and per-row error reporting.
- **Spending Visualizations:** View category expense breakdowns as horizontal progress bars in the web UI or ASCII bar charts in the terminal.
- **SQL Injection Protection:** Uses parameterized queries (`?` placeholders) across all database operations.

---

## Tech Stack

- **Language:** Python 3 (`sqlite3`, `http.server`, `urllib.parse`, `csv`, `datetime` standard libraries)
- **Frontend:** HTML5 & CSS3 (`f_interface.html`)
- **Database:** SQLite
- **Version Control:** Git & GitHub

---

## Project Structure

```text
finance/
├── .gitignore         # Excludes local SQLite database (*.db) and __pycache__/
├── README.md          # Project documentation
├── f_database.py      # Database initialization, schema setup, and core insert/query helpers
├── f_interface.html   # Web dashboard template with summary cards, forms, and spending bars
├── f_operations.py    # Business logic for CRUD operations, filtering, budgets, CSV imports, and charts
└── main.py            # Built-in HTTP web server and interactive CLI menu
```

---

## Database Schema

The application uses three relational tables in `finance.db`:

1. **`categories`**
   - `id` (`INTEGER PRIMARY KEY AUTOINCREMENT`)
   - `name` (`TEXT NOT NULL UNIQUE`)
   - `type` (`TEXT NOT NULL`) — `'income'` or `'expense'`

2. **`transactions`**
   - `id` (`INTEGER PRIMARY KEY AUTOINCREMENT`)
   - `date` (`TEXT NOT NULL`) — `YYYY-MM-DD`
   - `amount` (`REAL NOT NULL`)
   - `description` (`TEXT`)
   - `category_id` (`INTEGER NOT NULL`, Foreign Key referencing `categories(id)`)

3. **`budgets`**
   - `category_id` (`INTEGER PRIMARY KEY`, Foreign Key referencing `categories(id)`)
   - `monthly_limit` (`REAL NOT NULL`)

---

## How to Run

1. **Clone the repository and enter the project directory:**
   ```bash
   git clone <your-repository-url>
   cd finance
   ```

2. **Launch the Web Interface (Default):**
   ```bash
   python main.py
   ```
   *(Automatically initializes `finance.db`, starts the local server at `http://127.0.0.1:8000`, and opens it in your default browser. Press `Ctrl + C` in the terminal to stop the server.)*

3. **Launch the Command-Line Interface (CLI):**
   ```bash
   python main.py --cli
   ```

---

## CLI Usage Menu

```text
=== Personal Finance Tracker ===
1. Add Transaction
2. List All Transactions
3. Filter / Search Transactions
4. View Income & Expense Totals
5. View Categories
6. Merge Categories
7. Set Monthly Category Budget
8. Import Transactions from CSV
9. Category Spending Chart (ASCII)
0. Exit
```

---

## CSV Import Format

To import transactions using **CLI Option 8**, format your `.csv` file with the following headers:

```csv
date,amount,category,type,description
2026-11-18,45.50,Groceries,expense,Weekly fruit and veggies
2026-11-19,2500.00,Salary,income,November paycheck
2026-11-20,18.00,Transport,expense,Bus pass
```
