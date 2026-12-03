# Student Personal Expense Tracker

## Project Details

**Project Title:** Personal Expense Tracker  
**Team Name:** Tech Titans  
**Batch No.:** 15  

### Team Members
- Arushi Gusain
- Anvika Gadde
- Yug Nirwal

---

## Problem Statement

Students often receive a fixed monthly budget but spend money on different daily needs such as food, transport, study materials, shopping, and entertainment. Keeping track of these expenses manually can be difficult.

The **Student Personal Expense Tracker** is a C program that helps students record their daily expenses, view all recorded expenses, check category-wise spending, and monitor how much money is left from their monthly budget.

---

## Objectives

- To create a simple expense tracking system using C.
- To record daily student expenses.
- To organize expenses into different categories.
- To calculate total expenditure.
- To display category-wise spending.
- To compare total expenditure with the monthly budget.
- To warn the user when the budget is exceeded.

---

## Features

1. **Set Monthly Budget** - The user enters a monthly budget when the program starts.
2. **Add Expense** - Records the day, category, and amount of an expense.
3. **View All Expenses** - Displays all expenses entered by the user.
4. **Category Summary** - Shows total spending for each category.
5. **Monthly Budget Status** - Calculates total spent and remaining money.
6. **Over-Budget Warning** - Warns the user when spending exceeds the monthly budget.
7. **Menu-Driven Program** - The menu continues until the user selects Exit.

### Expense Categories

1. Food
2. Transport
3. College/Study
4. Clothes/Shopping
5. Entertainment
6. Other

---

## Algorithm

1. Start the program.
2. Ask the user to enter the monthly budget.
3. Display the main menu.
4. Ask the user to select an option.
5. If **Add Expense** is selected:
   - Enter the day.
   - Select the category.
   - Enter the amount.
   - Store the expense in the array.
6. If **View All Expenses** is selected:
   - Traverse the stored expenses.
   - Display each expense.
7. If **Category Summary** is selected:
   - Traverse all recorded expenses.
   - Use a switch statement to identify the category.
   - Calculate the total amount spent in each category.
   - Display the category-wise totals.
8. If **Monthly Budget Status** is selected:
   - Calculate the total expenditure.
   - Subtract total expenditure from the monthly budget.
   - Display the starting budget, total spent, and money left.
   - Display a warning if the budget has been exceeded.
9. Repeat the menu until the user selects **Exit**.
10. Stop the program.

---

## Pseudocode

```text
START

Input monthly budget

REPEAT

    Display Main Menu
    Input choice

    IF choice = 1
        Input day
        Input category
        Input amount
        Store expense

    ELSE IF choice = 2
        Display all expenses

    ELSE IF choice = 3
        Calculate category-wise spending
        Display category summary

    ELSE IF choice = 4
        Calculate total expenses
        Calculate remaining budget
        Display budget status

    ELSE IF choice = 5
        Exit program

    ELSE
        Display "Invalid choice"

UNTIL choice = 5

STOP
```

---

## C Programming Concepts Used

- Variables and Data Types
- Structures
- Arrays of Structures
- Functions
- `for` Loop
- `do-while` Loop
- `if-else` Statements
- `switch-case` Statements
- Global Variables
- Arithmetic Operations
- User Input using `scanf()`
- Output using `printf()`
- Function Return Values

---

## Compilation and Execution

Save the C program as:

```text
expense_tracker.c
```

### Compile using GCC

```bash
gcc expense_tracker.c -o expense_tracker
```

### Run on Linux

```bash
./expense_tracker
```

### Run on Windows

```bash
expense_tracker.exe
```

---

## Sample Test Case 1 - Adding an Expense

### Input

```text
Monthly Budget: Rs. 5000
Day: 3
Category: 1
Amount: Rs. 250
```

### Expected Output

```text
Expense added successfully!

Food            : Rs. 250.00
Transport       : Rs. 0.00
College/Study   : Rs. 0.00
Clothes/Shopping: Rs. 0.00
Entertainment   : Rs. 0.00
Other           : Rs. 0.00
```

### Actual Output

```text
Expense added successfully!

Food            : Rs. 250.00
Transport       : Rs. 0.00
College/Study   : Rs. 0.00
Clothes/Shopping: Rs. 0.00
Entertainment   : Rs. 0.00
Other           : Rs. 0.00
```

**Result: Passed**

---

## Sample Test Case 2 - Budget Status

### Input

```text
Monthly Budget: Rs. 5000
Total Spent: Rs. 1500
```

### Expected Output

```text
Starting Budget : Rs. 5000.00
Total Spent     : Rs. 1500.00
Money Left      : Rs. 3500.00

You still have Rs. 3500.00 left this month.
```

### Actual Output

```text
Starting Budget : Rs. 5000.00
Total Spent     : Rs. 1500.00
Money Left      : Rs. 3500.00

You still have Rs. 3500.00 left this month.
```

**Result: Passed**

---

## Sample Test Case 3 - Budget Exceeded

### Input

```text
Monthly Budget: Rs. 2000
Total Spent: Rs. 2500
```

### Expected Output

```text
Starting Budget : Rs. 2000.00
Total Spent     : Rs. 2500.00
Money Left      : Rs. -500.00

Warning! You are over budget by Rs. 500.00
```

### Actual Output

```text
Starting Budget : Rs. 2000.00
Total Spent     : Rs. 2500.00
Money Left      : Rs. -500.00

Warning! You are over budget by Rs. 500.00
```

**Result: Passed**

---

## Limitations

- Data remains available only while the program is running.
- The program uses six fixed expense categories.
- The day of the month is entered manually.

---

## Future Scope

- File handling for permanent storage.
- Date and month validation.
- Edit or delete an expense.
- Graphical user interface.
- Monthly expense history.

---

## Conclusion

The **Student Personal Expense Tracker** provides a simple way for students to record and monitor their monthly expenses. It demonstrates fundamental C programming concepts including structures, arrays, functions, loops, conditional statements, and switch-case statements.

The project can be further improved by adding permanent data storage, expense editing and deletion, and monthly spending history.
