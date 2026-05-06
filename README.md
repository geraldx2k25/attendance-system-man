# Attendance System

A desktop application for managing employee attendance built with Electron and React. It tracks attendance, manages employee data, and generates reports.

## Features

- **Attendance Dashboard**: View daily attendance status on a calendar and monthly statistics.
- **Data Upload**: Upload biometric `.dat` files or standard `.csv`, `.xls`, `.xlsx` files.
- **Employee Management**: Search for employees and edit their profiles.
- **Logs Console**: View and filter punch logs (In/Out times) by date.
- **Reports**: Generate monthly attendance reports and export them to PDF.
- **Theme Support**: Toggle between Dark and Light mode.
- **Local Database**: Stores data locally using SQLite.

## Tech Stack

- **Frontend**: React 18, Vite, Tailwind CSS (v4), Material UI, React Icons, FullCalendar
- **Backend**: Electron, Node.js, SQLite (`better-sqlite3`)
- **Utilities**: `xlsx`, `csv-parse`, `jspdf`, `electron-store`

## Usage Guide

### Importing Attendance Data

1. Click the **Upload (+)** button in the sidebar.
2. Select an attendance file (`.dat`, `.csv`, `.xls`, or `.xlsx`).
3. The app will process and save the records.

**Notes for file uploads:**

- `.dat` files from biometric devices are supported directly.
- For CSV or Excel files, include columns for `UserID` (or `EmployeeID`), `Date`, and `Time`. `EmployeeName` is optional.

## Project Structure

```text
attendance-system/
├── electron/               # Electron background processes
├── src/                    # React user interface components
├── release/                # Output folder for production builds
└── package.json            # Project dependencies and scripts
```

## License

© 2026 Gerald. All rights reserved.

This software is for personal use only and may not be copied, modified, or distributed.
