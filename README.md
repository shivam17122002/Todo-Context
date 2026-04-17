# Todo List App

A simple and clean todo list application built with React, Vite, and Tailwind CSS. The app lets users add, edit, complete, and delete tasks, while keeping data saved in `localStorage`.

## Features

- Add new todo items
- Edit existing todos
- Mark todos as completed
- Delete todos
- Persist todos in browser `localStorage`
- Responsive UI styled with Tailwind CSS

## Tech Stack

- React
- Vite
- Tailwind CSS
- Context API

## Project Structure

```text
Todo-List/
|-- public/
|-- src/
|   |-- Components/
|   |   |-- TodoForm.jsx
|   |   `-- TodoItem.jsx
|   |-- Contexts/
|   |   `-- TodoContext.js
|   |-- App.jsx
|   |-- index.css
|   `-- main.jsx
|-- package.json
`-- README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
npm install
```

### Run Locally

```bash
npm run dev
```

After starting the development server, open the local URL shown by Vite in your terminal.

## Available Scripts

```bash
npm run dev
npm run build
npm run preview
npm run lint
```

## How It Works

- `TodoForm` handles adding new tasks
- `TodoItem` handles editing, deleting, and marking a task as complete
- `TodoContext` shares todo actions across components
- `App.jsx` stores todo state and syncs it with `localStorage`

## Future Improvements

- Add task filters like All, Active, and Completed
- Add due dates or priorities
- Add drag-and-drop sorting
- Add dark/light theme toggle

## Author

Built as a React practice project.
