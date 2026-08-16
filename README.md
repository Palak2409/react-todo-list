# React To-Do List

A simple To-Do List application built using React and Vite.

## Features

- Add new tasks
- Delete tasks by clicking on them
- Controlled input using React state
- Component-based React structure
- Styled user interface
- Google Fonts integration

## Tech Stack

- React
- JavaScript
- Vite
- HTML
- CSS

## Project Structure

```text
react-todo-list/
├── public/
│   └── style.css
├── src/
│   ├── components/
│   │   ├── App.jsx
│   │   └── toDoItem.jsx
│   └── index.jsx
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── README.md
└── vite.config.js
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Palak2409/react-todo-list.git
```

### 2. Navigate to the project directory

```bash
cd react-todo-list
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL displayed in the terminal.

## How It Works

The application uses React's `useState` hook to manage the current input and the list of tasks.

When a task is added, it is stored in the task list and rendered using the `map()` method.

Each task is rendered through a separate `ToDoItem` component. Clicking a task passes its ID back to the parent component, where the selected task is removed using the `filter()` method.

## Future Improvements

- Mark tasks as completed
- Edit existing tasks
- Persist tasks using local storage
- Add task categories or priorities
- Add a task counter