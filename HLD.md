# High-Level Design (HLD) – To-Do List Manager

## 1. Project overview
The To-Do List Manager is a small web application built with Python and Streamlit. It allows a user to add, view, delete, search, and update the status of tasks. Task data is stored locally in a JSON file named `tasks.json`.

## 2. Objectives
- Provide a simple browser-based interface for managing personal tasks.
- Store tasks between application runs using a JSON file.
- Prevent empty task names and duplicate task names (case-insensitive comparison).
- Track each task as either `Pending` or `Completed`.
- Allow users to search using all or part of a task name.

## 3. Technology stack
| Technology | Purpose |
|---|---|
| Python | Application logic and data handling |
| Streamlit | Web user interface and interactive widgets |
| JSON | Persistent storage format for task records |
| `json` module | Converts between JSON text and Python objects |
| `os` module | Checks whether the data file exists |

## 4. Architecture
The application uses a simple single-process, file-based architecture:

1. **Presentation layer:** Streamlit page, sidebar navigation, text inputs, number inputs, radio controls, buttons, and status messages.
2. **Application logic layer:** Python conditional branches implement add, view, delete, complete, pending, search, and exit operations.
3. **Persistence layer:** `tasks.json` stores the list of task dictionaries. The `save_tasks()` function writes the current list to disk.

There is no separate backend server, database server, authentication system, or external API in the supplied implementation.

## 5. Data model
A task is represented as:
```json
{
    "name": "Prepare project report",
    "status": "Pending"
}
```
The whole file contains a JSON array of task objects. The application also supports migration of legacy string items to dictionaries with a default `Pending` status.

## 6. Main modules / files
- `app.py`: contains the UI, application logic, data loading, data conversion, and save function.
- `tasks.json`: stores task data. The uploaded version is an empty JSON array (`[]`).
- `requirements.txt`: lists Streamlit as the external Python dependency.

## 7. Application startup sequence
1. Import `json`, `os`, and `streamlit`.
2. Configure the Streamlit page and display the title.
3. Check whether `tasks.json` exists.
4. Load JSON data if it exists; otherwise start with an empty list.
5. Convert any legacy string task entries to the current dictionary structure.
6. Save the normalized data.
7. Display the sidebar menu and execute the selected feature.

## 8. Functional features
- **Add Task:** trims input, rejects empty names and duplicate names, creates a Pending task, and saves.
- **View Tasks:** lists all tasks with their number, name, and status.
- **Delete Task:** selects a task by number, asks for confirmation, removes it, and saves.
- **Mark Completed:** changes the selected task status to Completed and saves.
- **Mark Pending:** changes the selected task status to Pending and saves.
- **Search Task:** performs a case-insensitive partial match against task names.
- **Exit:** displays a thank-you message.

## 9. Non-functional considerations
- **Usability:** simple menu-driven interface.
- **Maintainability:** the current code is contained in one file and has comments, but feature logic could be separated into functions.
- **Reliability:** file writes are straightforward; error handling for invalid/corrupt JSON and file-system failures is not currently implemented.
- **Scalability:** JSON file storage is suitable for a small, single-user project, not concurrent multi-user usage or large datasets.
- **Security:** no login or access control is implemented. The app should not be exposed publicly with private task data without adding security controls.

## 10. Scope and limitations
This version is a local task manager. It does not include user accounts, due dates, reminders, task categories, cloud synchronization, multi-user access, or a database. These are possible future enhancements, not existing features.
