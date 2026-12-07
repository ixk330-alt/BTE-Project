# Hurricane Grill — Restaurant Order System

A Python app for a restaurant. Customers place dine-in or delivery orders, and a Pandas report analyzes the sales.

Built by: [Your Name] & [Partner's Name]

## Features
- **Menu** of food and drinks
- **Dine-in orders** and **delivery orders** (adds a $5 delivery fee)
- **Input checking**: the app handles typos, items not on the menu, and bad quantities without crashing
- **Sales report** (Pandas): total sales, items sold, sales by order type

## Python Concepts Used
| Concept | Where |
|---|---|
| Classes & inheritance | `MenuItem` → `Food`, `Drink`; `Order` → `DeliveryOrder` |
| Method overriding | `describe()`, `total()` and `order_type()` are redefined in the child classes |
| Recursion | `add_prices()` adds up an order one item at a time |
| Data structures | dictionary (menu), lists (orders, items) |
| Exceptions | `try/except` for `ValueError` (not a number) and `KeyError` (not on the menu) |
| Pandas | `DataFrame` + `groupby` in `sales_report()` |

## How to Run
1. You need Python 3 and pandas (`pip install pandas`). Google Colab already has pandas.
2. Open `Restaurant_App.ipynb` in Google Colab and click Runtime → Run all.
3. The app starts with 5 sample orders, so the report has data right away.

## Menu Options
```
1) Show menu  2) Place order  3) Sales report  4) Quit
```
