# To-Do List Application

## Overview

This project is a JavaScript-based To-Do List Application developed to demonstrate DOM Manipulation, Event Handling, State Management, and Local Storage usage.

The application allows users to create, update, delete, and manage tasks efficiently. All tasks are stored in the browser's Local Storage, ensuring data persistence even after page refreshes.

---

## Features

### CRUD Operations
- Create new tasks
- Read/View tasks
- Update/Edit existing tasks
- Delete tasks

### Task Management
- Mark tasks as Completed
- Undo completed tasks

### Filtering
- View All Tasks
- View Active Tasks
- View Completed Tasks

### Data Persistence
- Stores tasks using Browser Local Storage
- Retains data after page reload

### Dynamic DOM Manipulation
- Dynamically creates task elements
- Uses Event Delegation for efficient event handling

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- Local Storage API

---

## Project Structure

```text
todo-app/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## How to Run the Project

### Method 1: Open Directly

1. Download the project files.
2. Open the project folder.
3. Double-click on `index.html`.

The application will open in your browser.

### Method 2: VS Code Live Server

1. Open project in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

---

## Application Workflow

1. User enters a task.
2. Clicks the **Add** button.
3. Task is stored in the JavaScript state array.
4. Task is saved to Local Storage.
5. Task is displayed dynamically on the page.
6. User can:
   - Edit the task
   - Mark it completed
   - Delete it
7. Filters allow viewing tasks by status.

---



