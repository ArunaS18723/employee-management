# PeopleDesk – Employee Management Dashboard

A responsive employee management dashboard built with React and JavaScript.

## Features
- Dashboard statistics: total, active, inactive and on-leave employees
- Add, edit and delete employee records
- Search by employee name, email or job role
- Filter by department and employment status
- Sort by name or joining date
- Export filtered employee records to CSV
- Form validation for required fields and email
- Persistent data using browser localStorage
- Responsive sidebar and employee cards for mobile screens

## Tech stack
React 18, Vite, JavaScript, React Hooks, React Router DOM, Lucide React, CSS3.

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Demo data
The project starts with sample employee records. Changes are stored in localStorage in your browser. Use browser devtools to clear `peopledesk-employees` and restore the initial sample data.

## Note
This is a frontend portfolio demo. It does not connect to a real database or authentication service.
