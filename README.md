# To-do-list
Third project of intership 
# ✅ To-Do List App

A simple and user-friendly To-Do List application built with Python and Tkinter. This application allows users to add, delete, and save tasks with a graphical user interface (GUI).

---

## 📌 Features

- Add new tasks
- Delete completed tasks
- User-friendly GUI
- Automatically saves tasks to a file
- Loads saved tasks on startup
- Lightweight and beginner-friendly

---

## 🛠️ Technologies Used

- Python 3
- Tkinter (GUI Library)
- File Handling

---

## 📂 Project Structure

```
ToDo_List_App
│
├── todo.py
├── tasks.txt
├── README.md
└── screenshots
    ├── app.png
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/todo-list-app.git
```

### Navigate to Project Folder

```bash
cd todo-list-app
```

### Run Application

```bash
python todo.py
```

---

## ▶️ Usage

### Add a Task

1. Type a task in the input field.
2. Click **Add Task**.
3. The task will appear in the list and be saved automatically.

### Delete a Task

1. Select a task from the list.
2. Click **Delete Task**.
3. The task will be removed from both the list and the saved file.

---

## 📸 Screenshots

### Application Interface

![To-Do App](screenshots/app.png)

---

## 🧠 How It Works

### Adding Tasks

- User enters a task.
- Task is added to the Listbox.
- Task is saved in `tasks.txt`.

### Deleting Tasks

- User selects a task.
- Selected task is removed.
- File is updated automatically.

### Saving Data

All tasks are stored in:

```text
tasks.txt
```

Example:

```text
Study Python
Complete Assignment
Buy Milk
Exercise
```

### Loading Data

When the application starts:

- Reads tasks from `tasks.txt`
- Displays all saved tasks in the Listbox

---

## 📊 Example Workflow

### Add Tasks

```text
Study Python
Buy Milk
Exercise
```

### GUI Display

```text
Study Python
Buy Milk
Exercise
```

### Delete Task

```text
Buy Milk
```

### Updated List

```text
Study Python
Exercise
```

---

## 🎯 Learning Outcomes

This project helps understand:

- GUI Programming with Tkinter
- Event Handling
- File Handling
- Functions
- User Input Processing
- Data Persistence

---

## 🚀 Future Improvements

- Edit Existing Tasks
- Task Priorities
- Due Dates
- Dark Mode
- Task Categories
- Notifications and Reminders
- Database Integration (SQLite)

---

## 🧪 Sample Output

```text
+----------------------------------+
|         My To-Do List            |
|                                  |
| [____________________]           |
|                                  |
|     [ Add Task ]                 |
|                                  |
|   [ Delete Task ]                |
|                                  |
| Study Python                     |
| Buy Milk                         |
| Exercise                         |
|                                  |
+----------------------------------+
```

---

## 📚 Concepts Used

- Tkinter Widgets
- Labels
- Buttons
- Entry Fields
- Listbox
- Functions
- File Operations
- Exception Handling

---

## 👨‍💻 Author

Your Name

Python Internship Project

2026

---

## 📜 License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute it.
