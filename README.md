# Java Expense Tracker

A Java console application designed to help college students record, categorize, and track their spending.

## Problem

Many college students, myself included, struggle to manage their spending because small purchases can quickly add up without them noticing.

The goal of this project is to provide a simple way for users to record their purchases, monitor their total spending, and see how much money they spend in different categories.

## Features

- Add expenses with a name, category, amount, and date.
- View all recorded expenses.
- Calculate total spending.
- Filter expenses by category.
- Calculate total spending for a specific category.
- Automatically save and load expenses between sessions.
- Handle invalid user inputs and file errors.

## How It Works

The application uses a console menu to allow users to interact with their expense records. Each expense is stored as an Expense object in an ArrayList. When an expense is added, the records are saved to a CSV file so that they can be loaded the next time the application is opened.

### System Architecture

![System Architecture](SystemDiagram.drawio.png)

### Project Structure

- `src/Main.java` - Handles the console menu, user input, and input validation.
- `src/Expense.java` - Stores the name, category, amount, and date of an individual expense.
- `src/ExpenseTracker.java` - Manages expense records, spending calculations, category filtering, and file operations.
- `tests/ExpenseTest.java` - Manually verifies the Expense class constructor, getters, and display formatting.
- `docs/Testing.md` - Documents feature testing and MVP regression testing.
- `expenses.csv` - Stores saved expense records locally and is automatically created when an expense is successfully added. This file is excluded from version control.

## Technologies Used

- **Java:** Main programming language used to develop the application.
- **ArrayList in Java:** Stores and manages expense records.
- **Java File I/O:** Saves and loads expense data between sessions.
- **Java Scanner:** Handles user input through the console.
- **Java LocalDate:** Stores and validates expense dates.
- **Java Exception Handling:** Handles invalid inputs and file errors.
- **Git and GitHub:** Used for version control and tracking project development.
- **VS Code:** Development environment used to write and test the application.

## Minimum Viable Product (MVP)

The four main features of the MVP are:

1. Adding and recording expenses.
2. Viewing recorded expenses.
3. Calculating total spending.
4. Saving and loading expenses using files.

All four MVP features have been implemented and tested.

## Additional Feature

Category filtering was implemented after completing the MVP. This feature allows users to view expenses belonging to a specific category and calculate the total spending for that category.

Category filtering is case-insensitive and was developed on a separate feature branch. The feature and existing MVP functionality were tested before the branch was merged into main.

## How to Run

### Requirements

- Java Development Kit (JDK 17 or newer)
- Git

No external libraries are required.

### Setup Instructions

1. Clone the repository:

```bash
git clone https://github.com/Triclusters/Java-Expense-Tracker.git
```

2. Enter the project directory:

```bash
cd Java-Expense-Tracker
```

3. Compile the Java files:

```bash
javac src/Main.java src/Expense.java src/ExpenseTracker.java
```

4. Run the application:

```bash
java -cp src Main
```

Run the application from the project directory so that expense records are saved and loaded from the same location.

### Example Input and Output

Adding an expense when running the application for the first time:

```text
Welcome to Java Expense Tracker!
No saved expenses found.

1. Add Expense
2. View Expenses
3. View Total Spending
4. Filter by Category
5. Exit
Enter your choice: 1
Enter expense name: Lunch
Enter category: Food
Enter amount: 12.50
Enter date (YYYY-MM-DD): 2026-11-28
Expense added successfully!
```

Viewing recorded expenses by selecting option 2:

```text
Recorded Expenses:
1. Lunch | Food | $12.50 | 2026-11-28
```

Calculating total spending by selecting option 3:

```text
Total spending: $12.50
```

Filtering expenses by selecting option 4:

```text
Enter category: Food

Matching Expenses:
1. Lunch | Food | $12.50 | 2026-11-28
Category total: $12.50
```

Expenses are automatically saved to `expenses.csv` and loaded when the application is restarted.

## Testing

The application was manually tested to verify that the MVP and additional category filtering feature work correctly.

Testing included:

- Adding and viewing expenses.
- Calculating total spending.
- Saving and loading expense records.
- Filtering expenses by category.
- Calculating category spending totals.
- Handling invalid amounts and dates.
- Handling empty categories and invalid menu choices.
- Handling unexpected termination of console input.
- Handling file saving and loading errors.

Detailed feature testing and MVP regression testing results can be found in [Testing.md](docs/Testing.md).

## Development Roadmap

### Completed Features

- [x] Set up the project with initial Java files.
- [x] Create the Expense class to store expense information.
- [x] Implement expense recording.
- [x] Implement expense viewing.
- [x] Calculate total spending.
- [x] Implement file saving and loading.
- [x] Implement category filtering.
- [x] Calculate category spending totals.
- [x] Implement input validation and file error handling.
- [x] Perform feature testing and MVP regression testing.

### Future Features

- [ ] Implement monthly budgeting.
- [ ] Add functionality for editing and deleting expenses.
- [ ] Add spending summaries and charts.

## Project Status

All four MVP features and the additional category filtering feature have been implemented and tested. Future development could focus on monthly budgeting, expense management, and more detailed spending summaries.

## Demo Video

[Demo Video](https://www.youtube.com/watch?v=V-cQQB9VAVw)