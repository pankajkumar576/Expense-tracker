# Expense Tracker project

This is a browser-based implementation of the Expense Tracker described in the report. The report proposes platform-independent requirements rather than naming a programming language or database, so this project uses a single HTML file with CSS and JavaScript.

## Run it

Open `index.html` in a current browser. No installation or internet connection is required. The sample transactions appear on the first run. New and edited records are saved in the browser's local storage on that device.

## Included features

- Add, edit, and delete income and expense records
- Validate positive amounts and dates
- Store a date, category, and optional description for each record
- Filter transactions and totals by month and category
- Calculate income, expenses, and remaining balance
- Responsive layout for desktop and mobile screens

## Sample output on first run

The included December 2026 sample records produce:

| Summary | Amount |
| --- | ---: |
| Total income | ₹55,000.00 |
| Total expenses | ₹10,950.00 |
| Balance | ₹44,050.00 |

The transaction history shows the five sample entries used for these totals. You can delete the samples or clear the browser's site data to restore them.

## Data note

Transactions stay in the browser profile used to open the app; they are not synchronized or backed up. This is a small academic demonstration and does not connect to banks, provide authentication, or replace accounting or tax software.
