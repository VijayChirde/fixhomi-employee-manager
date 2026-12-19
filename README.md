# Fixhomi Employee Attendance & Payroll Manager

A lightweight, responsive employee attendance and payroll web app built with HTML, CSS and vanilla JavaScript. It can be hosted on GitHub Pages without a build step or paid hosting.

## Features
- Month/year attendance calendar with Present and Absent marking per employee.
- Employee directory: name, role, permanent/part-time, joining date, active status, monthly salary or per-day wages.
- Monthly salary automatically converts to a daily rate using the number of calendar days in the selected month.
- Sundays and declared company holidays are paid off days and cannot be marked absent.
- Employees appear in the calendar only from their joining date.
- Monthly payroll summary, salary deductions, CSV export, JSON backup and restore.
- Responsive layout with Fixhomi logo and blue/orange brand styling.

## Run locally
You can open `index.html` directly in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish using GitHub Pages
1. Create a new GitHub repository (for example, `fixhomi-employee-manager`).
2. Upload all files and the `assets` folder from this project to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the URL shown in the Pages section.

## Important data and payroll notes
- Data is stored in the browser's `localStorage` on the device/browser where it is used. It is not synced across devices or users. Use **Backup data** regularly.
- For monthly-paid employees, daily wage = monthly salary ÷ calendar days in the selected month. Each recorded absence deducts one daily wage. Sundays and declared holidays are never deducted.
- For per-day-paid employees, net pay = daily wage × (Present days + paid Sunday/holiday days). Absences are unpaid.
- Employees are included in payroll only if their joining date is on or before the last day of the selected month. Attendance before the joining date is not available.
- This is a simple attendance/payroll tracker, not a statutory payroll, tax, PF, ESIC or payslip compliance system.
