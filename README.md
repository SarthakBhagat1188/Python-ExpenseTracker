Personal Expense Tracker (Python & NumPy)

A command-line expense tracker built in Python to log daily spending and calculate basic summary statistics using NumPy. Created as a first-year B.Sc. Computer Science practice project to apply core Python data structures and numerical arrays.

Features

• Add Expenses: Record expenses with a category (e.g., Food, Travel, Other) and amount in Rupees (₹).
• Automatic Category Tracking: Uses a Python set to keep a duplicate-free list of spending categories.
• Spending Summary: Uses NumPy to calculate total spending, average expense, highest single expense, and lowest single expense.
• Empty-State Check: Safely handles viewing the summary before any entries are added.

Concepts & Tools Used

• Python Basics: while loops, conditional statements (if/elif/else), list comprehensions
• Data Structures: Lists, Dictionaries, Sets
• Libraries: NumPy (np.array, np.sum, np.mean, np.max, np.min)

How to Run

1. Install NumPy if you don't have it already:
pip install numpy
2. Open ExpensesTracker.ipynb in Jupyter Notebook or Google Colab and run the code cell.

Future Improvements

• Save and load expenses permanently using a .csv file so data persists after exiting.
• Add an option to filter expenses and calculate totals by category.
• Visualize category-wise spending with Matplotlib.
