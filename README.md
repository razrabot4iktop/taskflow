# TaskFlow

[![Maintainability](https://qlty.sh/gh/razrabot4iktop/projects/taskflow/maintainability.svg)](https://qlty.sh/gh/razrabot4iktop/projects/taskflow)

**TaskFlow** is a simple task management application built with Vue 3. It helps users organize daily tasks, track their progress and manage completed tasks.

## Demo

[Open TaskFlow](https://razrabot4iktop.github.io/taskflow/)

## Features

- Add new tasks
- Edit existing tasks
- Delete tasks
- Mark tasks as completed or active
- Filter tasks by status (All, Active, Completed)
- Display task statistics
- Clear all completed tasks
- Save tasks in LocalStorage
- Responsive design

## Technologies

- Vue 3
- JavaScript
- Vite
- Bootstrap 5
- CSS
- LocalStorage
- Git and GitHub
- GitHub Pages

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/razrabot4iktop/taskflow.git
   ```

2. Navigate to the project directory:

   ```bash
   cd taskflow
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

## Build

To build the project for production:

```bash
npm run build
```

## Project Structure

```text
taskflow/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Data Storage

Tasks are stored locally in the browser using LocalStorage. The application does not require a backend server or database.

## Deployment

The application is deployed using GitHub Pages.

## Author

Developed as part of a practical training project.
