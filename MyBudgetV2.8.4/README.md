# MyBudget 2.8.0

A responsive personal income and expense manager. No account or sign-in is required.

## Languages
English, French, Arabic (RTL), Spanish, German, and Simplified Chinese. The selected language is stored in the current browser.

## Features
- Dashboard with income, expenses, net balance, and savings rate.
- Transactions with editing, duplication, monthly recurrence, notes, tags, and an optional receipt/image/PDF attachment (up to 1.5 MB per transaction).
- Multiple wallets and wallet-to-wallet transfers.
- Bills with weekly, monthly, yearly, or one-time schedules, payment history, and browser reminders while the app is open.
- Savings goals with a contribution history.
- Category budgets, charts, CSV export, and JSON backup/restore.
- Light/dark themes, currency display, and date formatting.

## Run
1. Extract the ZIP archive.
2. Open `index.html` in a modern browser.
3. Internet access is required for Bootstrap and Chart.js CDN assets. Core data entry and storage use browser JavaScript and LocalStorage.

## Privacy and backups
Data is stored in LocalStorage in the current browser only; it is not synchronized across devices. Attachments are stored inside the JSON data and can increase backup size. Keep regular backups. Import validates the file structure and transaction/goal records before replacing current data. Changing currency changes display formatting only and does not convert stored amounts.

Bill notifications use the browser Notification API and are checked only while MyBudget is open. They are not background or guaranteed reminders.

This is a front-end application. Do not rely on LocalStorage or client-side JavaScript alone to secure paid features or payment verification; use secure server-side validation or a trusted payment provider.

## Version 2.8.0
- Added transaction notes, tags, and small receipt/image/PDF attachments.
- Added bill recurrence frequencies and payment history.
- Added optional browser reminders for bills due within three days.
- Added savings-goal contribution history.
- Improved JSON backup metadata and import validation.
- Expanded translations, including the Edit transaction dialog.
- Preserved backward compatibility with existing MyBudget JSON data.
