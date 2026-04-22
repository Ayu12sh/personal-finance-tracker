# 💰 Personal Finance Tracker

A Python-based personal finance tracking application that helps users 
manage income and expenses, auto-categorize transactions, and visualize 
monthly spending patterns.

## 🚀 Features
- Add income and expense transactions manually
- Import real bank statements via CSV files automatically
- Auto-categorizes transactions using keyword matching (Food, Rent, Utilities, Transport, Entertainment, Shopping)
- Monthly summary showing total income, expenses and balance
- Visual spending reports with bar and pie charts
- Duplicate transaction detection on CSV import

## 🛠️ Technologies Used
- Python
- SQLite (Database)
- Pandas
- Matplotlib
- Jupyter Notebook
- CSV Processing

## 📊 Sample Output
- Total Income: $1,300.00
- Total Expenses: $1,271.46
- Balance: $28.54
- Spending breakdown by category with bar and pie charts

## 📁 Project Structure
- Untitled13.ipynb — Main application notebook
- bank_statement.csv — Sample bank statement CSV

## ⚙️ How to Run
1. Clone the repository
2. Install dependencies: pip install pandas matplotlib
3. Open Untitled13.ipynb in Jupyter Notebook
4. Run all cells from top to bottom
5. Import your own bank CSV or add transactions manually

## 💡 How Auto-Categorization Works
When you add a transaction, the app scans the description 
for keywords and assigns a category automatically:
- McDonald's lunch → Food
- Electric bill → Utilities
- Uber to campus → Transport
- Netflix subscription → Entertainment

## 👨‍💻 Author
Ayush Silwal — Computer Science Junior at St. Cloud State University
GitHub: https://github.com/Ayu12sh
