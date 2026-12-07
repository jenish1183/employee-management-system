# Employee Management System

A simple task management app built with React where an **admin** assigns tasks to employees and each **employee** sees the tasks assigned to them. It runs fully in the browser and saves data in `localStorage`, so no backend or database is needed.

## Features

- **Role-based login** with separate admin and employee dashboards
- **Admin dashboard**
  - Create a task with title, date, category and description
  - Assign it to an employee by name (not case-sensitive)
  - Overview table of every employee's tasks (new, active, completed, failed)
- **Employee dashboard**
  - Task counts at a glance
  - Task cards colour-coded by status (new, active, completed, failed)
- **Data persists** across page refreshes using `localStorage`
- Input check: an alert appears if you assign a task to an employee that doesn't exist

## Tech Stack

- [React](https://react.dev/) (Context API for shared state)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- Browser `localStorage` for data

