# Student Budget Tracker

A Java console application that helps students manage their money: record expenses, set a monthly budget for each category (food, transport, books…), and get warned before going over budget.

This was a team project built with object-oriented programming in Java. **This repository contains my part: the service layer** (`ExpenseManager`) and the `Student` model.

## Features
- Add, edit and delete expenses
- Monthly budget per category, with an alert when a budget is close to or over its limit
- Filter expenses by category or by month
- Keyword search across descriptions and categories
- Sort by date or by amount
- Statistics: total spent in a month, most expensive expense
- Students saved and loaded as CSV lines

## OOP concepts used
| Concept | Where |
|---|---|
| Encapsulation | `Student` and expense models with private fields and getters/setters |
| Polymorphism | `ExpenseManager` works on the abstract `Expense` type; each subclass has its own `validate()` and `getSummary()` |
| Interfaces | `Budget` implements `Alertable` (`checkAlert()`) |
| Collections | `ArrayList` for expenses, `HashMap` for budgets by category, `Collections.sort()` with comparators |
| Custom exceptions | `InvalidAmountException`, `ExpenseNotFoundException`, `BudgetExceededException` |
| String handling | case-insensitive search and filters, CSV parsing, formatted output |

## Project structure
```
src/
├── model/Student.java            Student: identity, monthly income, CSV conversion
└── service/ExpenseManager.java   Expense CRUD, budgets, search, sort, filters, statistics
```

## Tech stack
Java (standard library only)

## Author
**Ahmed Ahrabar** — [@ahmedahrabar-hub](https://github.com/ahmedahrabar-hub) (service layer)
