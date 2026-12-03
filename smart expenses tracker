import csv
import sqlite3
from datetime import date, datetime

DB_FILE = "expenses.db"
DEFAULT_CATEGORIES = ["Food", "Travel", "Rent", "Shopping", "Bills", "Health", "Fun", "Other"]


# Database functions
def get_conn():
    conn = sqlite3.connect(DB_FILE)
    cur = conn.cursor()
    cur.execute(
        """CREATE TABLE IF NOT EXISTS expenses (
               id INTEGER PRIMARY KEY AUTOINCREMENT,
               amount REAL NOT NULL CHECK (amount > 0),
               category TEXT NOT NULL,
               note TEXT DEFAULT '',
               date TEXT NOT NULL)"""
    )
    cur.execute("CREATE TABLE IF NOT EXISTS budget (month TEXT PRIMARY KEY, limit_amt REAL NOT NULL)")
    conn.commit()
    return conn


def add_expense(conn, amount, category, note, d):
    cur = conn.cursor()
    cur.execute(
        "INSERT INTO expenses (amount, category, note, date) VALUES (?, ?, ?, ?)",
        (amount, category, note, d),
    )
    conn.commit()


def query_expenses(conn, category=None, start=None, end=None, keyword=None):
    sql = "SELECT id, amount, category, note, date FROM expenses WHERE 1=1"
    params = []
    if category:
        sql += " AND LOWER(category) = LOWER(?)"
        params.append(category)
    if start:
        sql += " AND date >= ?"
        params.append(start)
    if end:
        sql += " AND date <= ?"
        params.append(end)
    if keyword:
        sql += " AND LOWER(note) LIKE ?"
        params.append("%" + keyword.lower() + "%")
    sql += " ORDER BY date DESC, id DESC"
    cur = conn.cursor()
    cur.execute(sql, params)
    return cur.fetchall()


def month_total(conn, month):
    cur = conn.cursor()
    cur.execute("SELECT SUM(amount) FROM expenses WHERE substr(date, 1, 7) = ?", (month,))
    row = cur.fetchone()
    if row[0] is None:
        return 0.0
    return row[0]


# Input validation helpers
def ask_amount(prompt="Amount (Rs.): "):
    while True:
        try:
            value = float(input(prompt))
            if value <= 0:
                print("  Please enter a positive number.")
                continue
            return round(value, 2)
        except ValueError:
            print("  Please enter a positive number.")


def ask_date(prompt="Date YYYY-MM-DD (Enter = today): ", allow_blank=True):
    while True:
        raw = input(prompt).strip()
        if not raw and allow_blank:
            return None
        try:
            parsed = datetime.strptime(raw, "%Y-%m-%d")
            return parsed.strftime("%Y-%m-%d")
        except ValueError:
            print("  Invalid date. Use the format YYYY-MM-DD.")


def ask_category():
    for i in range(len(DEFAULT_CATEGORIES)):
        print(f"  {i + 1}. {DEFAULT_CATEGORIES[i]}")
    raw = input("Category (number or type your own): ").strip()
    if raw.isdigit():
        num = int(raw)
        if 1 <= num <= len(DEFAULT_CATEGORIES):
            return DEFAULT_CATEGORIES[num - 1]
    if raw:
        return raw.title()
    return "Other"


def ask_id(conn):
    try:
        eid = int(input("Expense ID: "))
    except ValueError:
        print("  ID must be a number.")
        return None
    cur = conn.cursor()
    cur.execute("SELECT id FROM expenses WHERE id = ?", (eid,))
    if cur.fetchone() is None:
        print("  No expense with that ID.")
        return None
    return eid


# Display helper
def show(rows):
    if not rows:
        print("  No expenses found.")
        return
    print(f"\n{'ID':<5}{'Date':<12}{'Category':<12}{'Amount':>10}  Note")
    print("-" * 55)
    total = 0.0
    for r in rows:
        # r = (id, amount, category, note, date)
        print(f"{r[0]:<5}{r[4]:<12}{r[2]:<12}{r[1]:>10.2f}  {r[3]}")
        total += r[1]
    print("-" * 55)
    print(f"{'Total':<29}{total:>10.2f}")


# Menu actions
def do_add(conn):
    amount = ask_amount()
    category = ask_category()
    note = input("Note (optional): ").strip()
    d = ask_date()
    if d is None:
        d = str(date.today())
    add_expense(conn, amount, category, note, d)
    print("  Expense added.")
    check_budget(conn, d[:7])


def do_view(conn):
    rows = query_expenses(conn)
    show(rows)


def do_filter(conn):
    cat = input("Category (blank = any): ").strip() or None
    start = ask_date("From date (blank = any): ")
    end = ask_date("To date (blank = any): ")
    kw = input("Search note for (blank = any): ").strip() or None
    rows = query_expenses(conn, cat, start, end, kw)
    show(rows)


def do_edit(conn):
    show(query_expenses(conn))
    eid = ask_id(conn)
    if eid is None:
        return
    print("Enter new values (leave blank to keep current).")
    raw = input("Amount: ").strip()
    cat = input("Category: ").strip().title()
    note = input("Note: ").strip()
    d = ask_date("Date YYYY-MM-DD: ")

    cur = conn.cursor()
    if raw:
        try:
            new_amt = round(float(raw), 2)
            if new_amt > 0:
                cur.execute("UPDATE expenses SET amount = ? WHERE id = ?", (new_amt, eid))
            else:
                print("  Amount ignored (must be a positive number).")
        except ValueError:
            print("  Amount ignored (not a number).")
    if cat:
        cur.execute("UPDATE expenses SET category = ? WHERE id = ?", (cat, eid))
    if note:
        cur.execute("UPDATE expenses SET note = ? WHERE id = ?", (note, eid))
    if d:
        cur.execute("UPDATE expenses SET date = ? WHERE id = ?", (d, eid))
    conn.commit()
    print("  Expense updated.")


def do_delete(conn):
    show(query_expenses(conn))
    eid = ask_id(conn)
    if eid is not None:
        confirm = input("Delete this expense? (y/n): ").strip().lower()
        if confirm == "y":
            cur = conn.cursor()
            cur.execute("DELETE FROM expenses WHERE id = ?", (eid,))
            conn.commit()
            print("  Deleted.")


def do_summary(conn):
    cur = conn.cursor()
    print("\nBy category:")
    cur.execute("SELECT category, SUM(amount) FROM expenses GROUP BY category ORDER BY SUM(amount) DESC")
    for r in cur.fetchall():
        print(f"  {r[0]:<12}{r[1]:>10.2f}")

    print("\nBy month:")
    cur.execute("SELECT substr(date, 1, 7), SUM(amount) FROM expenses GROUP BY substr(date, 1, 7) ORDER BY substr(date, 1, 7) DESC")
    for r in cur.fetchall():
        print(f"  {r[0]:<12}{r[1]:>10.2f}")

    cur.execute("SELECT SUM(amount), COUNT(*) FROM expenses")
    row = cur.fetchone()
    if row[1] > 0:
        avg = row[0] / row[1]
        print(f"\nTotal: {row[0]:.2f} across {row[1]} expenses (avg {avg:.2f})")


def do_budget(conn):
    month = date.today().strftime("%Y-%m")
    limit = ask_amount(f"Budget limit for {month} (Rs.): ")
    cur = conn.cursor()
    cur.execute("SELECT month FROM budget WHERE month = ?", (month,))
    if cur.fetchone():
        cur.execute("UPDATE budget SET limit_amt = ? WHERE month = ?", (limit, month))
    else:
        cur.execute("INSERT INTO budget (month, limit_amt) VALUES (?, ?)", (month, limit))
    conn.commit()
    print("  Budget saved.")
    check_budget(conn, month)


def check_budget(conn, month):
    cur = conn.cursor()
    cur.execute("SELECT limit_amt FROM budget WHERE month = ?", (month,))
    row = cur.fetchone()
    if row is None:
        return
    spent = month_total(conn, month)
    limit = row[0]
    pct = (spent / limit) * 100
    if spent > limit:
        print(f"  WARNING: over budget for {month}! Spent {spent:.2f} of {limit:.2f}.")
    elif pct >= 80:
        print(f"  Heads up: {pct:.0f}% of your {month} budget is used.")


def do_export(conn):
    name = input("File name (default expenses.csv): ").strip()
    if not name:
        name = "expenses.csv"
    rows = query_expenses(conn)
    f = open(name, "w", newline="", encoding="utf-8")
    w = csv.writer(f)
    w.writerow(["id", "date", "category", "amount", "note"])
    for r in rows:
        w.writerow([r[0], r[4], r[2], r[1], r[3]])
    f.close()
    print(f"  Exported {len(rows)} expenses to {name}.")


def do_chart(conn):
    try:
        import matplotlib.pyplot as plt
    except ImportError:
        print("  Install matplotlib first: pip install matplotlib")
        return
    cur = conn.cursor()
    cur.execute("SELECT category, SUM(amount) FROM expenses GROUP BY category")
    data = cur.fetchall()
    if not data:
        print("  Nothing to chart yet.")
        return
    cats = []
    totals = []
    for r in data:
        cats.append(r[0])
        totals.append(r[1])
    plt.bar(cats, totals)
    plt.title("Spending by Category")
    plt.ylabel("Rs.")
    plt.tight_layout()
    plt.show()


def main():
    conn = get_conn()
    print("=== Expense Tracker ===")
    while True:
        print()
        print("1. Add expense")
        print("2. View all")
        print("3. Filter / search")
        print("4. Edit expense")
        print("5. Delete expense")
        print("6. Summary")
        print("7. Set monthly budget")
        print("8. Export to CSV")
        print("9. Chart by category")
        print("0. Quit")
        choice = input("Choose: ").strip()

        if choice == "0":
            print("Goodbye!")
            break
        elif choice == "1":
            do_add(conn)
        elif choice == "2":
            do_view(conn)
        elif choice == "3":
            do_filter(conn)
        elif choice == "4":
            do_edit(conn)
        elif choice == "5":
            do_delete(conn)
        elif choice == "6":
            do_summary(conn)
        elif choice == "7":
            do_budget(conn)
        elif choice == "8":
            do_export(conn)
        elif choice == "9":
            do_chart(conn)
        else:
            print("  Invalid choice.")
    conn.close()


if __name__ == "__main__":
    main()