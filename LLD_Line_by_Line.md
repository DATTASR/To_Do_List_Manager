# Low-Level Design (LLD) – Line-by-Line Code Documentation

## Project: To-Do List Manager

**Source file:** `app.py`  
**Data file:** `tasks.json`  
**Framework:** Streamlit  
**Language:** Python

### Purpose
This document explains the supplied `app.py` source line by line. The line numbers refer to the original uploaded file. Blank lines are shown as spacing in the source and intentionally have no separate executable meaning.

### Data structure used
Each task is stored as a Python dictionary with two keys:
```python
{"name": "Example task", "status": "Pending"}
```
The dictionaries are stored in a list named `tasks` and serialized to `tasks.json` as JSON.

### Line-by-line explanation

| Line | Source code | Explanation |
|---:|---|---|
| 2 | `# Import the JSON module` | Imports Python's built-in JSON module. It is used to read task data from and write task data to tasks.json. |
| 3 | `import json` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 5 | `# Import the operating system module` | Imports Python's built-in operating-system module. The program uses it to check whether tasks.json exists. |
| 6 | `import os` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 8 | `# Import Streamlit` | Imports Streamlit and gives it the short alias st. The alias is used for Streamlit page elements, inputs, buttons, and messages. |
| 9 | `import streamlit as st` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 12 | `# Configure the webpage` | Comment: identifies the page-configuration section. |
| 13 | `st.set_page_config(` | Calls Streamlit's page configuration function. This must be called before other Streamlit elements. |
| 14 | `    page_title="To-Do List Manager",` | Sets the browser-tab/page title to 'To-Do List Manager'. |
| 15 | `    layout="centered"` | Sets the page layout to centered. |
| 16 | `)` | Closes the set_page_config function call. |
| 18 | `# Display project title` | Comment: identifies the project-title display section. |
| 19 | `st.title("===== TO-DO LIST MANAGER =====")` | Displays the main project heading in the Streamlit page. |
| 22 | `# Check whether tasks.json exists` | Comment: identifies the check for an existing task-data file. |
| 23 | `if os.path.exists("tasks.json"):` | Checks whether a file named tasks.json exists in the application's current working directory. |
| 25 | `    # Open the JSON file in read mode` | Comment: identifies opening the existing JSON file for reading. |
| 26 | `    with open("tasks.json", "r") as file:` | Opens tasks.json in read mode ('r'). The with statement automatically closes the file after the indented block. |
| 28 | `        # Load saved tasks into the Python list` | Comment: identifies loading the saved JSON data into Python. |
| 29 | `        tasks = json.load(file)` | Reads and converts the JSON content into Python data, assigning it to the tasks variable. |
| 31 | `else:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 32 | `    # Create an empty list if the file does not exist` | Comment: explains the fallback when the data file is missing. |
| 33 | `    tasks = []` | Initializes tasks as an empty list when tasks.json does not exist. |
| 36 | `# Function to save tasks into JSON file` | Comment: introduces the function responsible for saving task data. |
| 37 | `def save_tasks():` | Defines save_tasks(). It uses the tasks variable created at the top level of the script. |
| 39 | `    with open("tasks.json", "w") as file:` | Opens tasks.json in write mode ('w'). This creates the file if missing and replaces its previous contents if it exists. |
| 41 | `        json.dump(tasks, file, indent=4)` | Serializes the current tasks list as JSON and writes it to the file. indent=4 makes the JSON easier to read. |
| 44 | `# Convert old string tasks into dictionary format` | Comment: identifies conversion of older string-based task records into the current dictionary format. |
| 45 | `for index in range(len(tasks)):` | Loops over valid list indexes from zero through len(tasks)-1. |
| 47 | `    if isinstance(tasks[index], str):` | Checks whether the current task item is a string. This supports older data saved as plain strings. |
| 49 | `        tasks[index] = {` | Replaces a string task with a dictionary containing its task name and status. |
| 50 | `            "name": tasks[index],` | Stores the old string value under the 'name' key. |
| 51 | `            "status": "Pending"` | Assigns the default status 'Pending' to the converted task. |
| 52 | `        }` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 54 | `# Save tasks in the new format` | Comment: identifies saving after the old data has been converted. |
| 55 | `save_tasks()` | Calls save_tasks() so the converted structure is persisted in tasks.json. |
| 58 | `# Website menu` | Comment: introduces the navigation menu. |
| 59 | `choice = st.sidebar.radio(` | Creates a radio-button menu in the Streamlit sidebar and stores the selected option in choice. |
| 60 | `    "Menu",` | Sets the menu label to 'Menu'. |
| 61 | `    [` | Starts the list of available menu options. |
| 62 | `        "Add Task",` | Adds the Add Task menu option. |
| 63 | `        "View Tasks",` | Adds the View Tasks menu option. |
| 64 | `        "Delete Task",` | Adds the Delete Task menu option. |
| 65 | `        "Mark Task as Completed",` | Adds the Mark Task as Completed menu option. |
| 66 | `        "Mark Task as Pending",` | Adds the Mark Task as Pending menu option. |
| 67 | `        "Search Task",` | Adds the Search Task menu option. |
| 68 | `        "Exit"` | Adds the Exit menu option. |
| 69 | `    ]` | Closes the menu options list. |
| 70 | `)` | Closes the st.sidebar.radio() call. |
| 73 | `# Option 1: Add Task` | Comment: introduces the Add Task feature. |
| 74 | `if choice == "Add Task":` | Runs this branch only when the user selects Add Task. |
| 76 | `    st.subheader("1. Add Task")` | Displays the Add Task section heading. |
| 78 | `    task = st.text_input("Enter your task:")` | Displays a text input and stores the entered task text in task. |
| 80 | `    if st.button("Add"):` | Checks whether the user clicked the Add button. |
| 82 | `        task = task.strip()` | Removes whitespace from the beginning and end of the entered task name. |
| 84 | `        if task == "":` | Checks whether the cleaned task name is an empty string. |
| 85 | `            st.error("Task cannot be empty!")` | Displays an error message if the user submits an empty task. |
| 87 | `        elif task.lower() in [` | Otherwise, begins checking for a duplicate task name. |
| 88 | `            t["name"].lower() for t in tasks` | Builds a list of existing task names converted to lowercase, then checks whether the new lowercase name is in that list. |
| 89 | `        ]:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 90 | `            st.error("Task already exists!")` | Closes the list comprehension and duplicate-check expression. |
| 92 | `        else:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 94 | `            new_task = {` | Creates a dictionary for the new task. |
| 95 | `                "name": task,` | Stores the entered task name in the dictionary's 'name' field. |
| 96 | `                "status": "Pending"` | Sets the new task's initial status to 'Pending'. |
| 97 | `            }` | Closes the new_task dictionary. |
| 99 | `            tasks.append(new_task)` | Adds the new task dictionary to the tasks list. |
| 101 | `            save_tasks()` | Saves the updated task list to tasks.json. |
| 103 | `            st.success("Task added successfully!")` | Displays a success message after the task has been added and saved. |
| 106 | `# Option 2: View Tasks` | Comment: introduces the View Tasks feature. |
| 107 | `elif choice == "View Tasks":` | Runs this branch when View Tasks is selected, provided the Add Task condition was false. |
| 109 | `    st.subheader("2. View Tasks")` | Displays the View Tasks section heading. |
| 111 | `    if len(tasks) == 0:` | Checks whether the tasks list contains zero items. |
| 113 | `        st.info("No tasks available!")` | Displays an informational message when there are no tasks. |
| 115 | `    else:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 117 | `        st.write("Your Tasks:")` | Displays a label before listing the tasks. |
| 119 | `        for index, task in enumerate(tasks, start=1):` | Loops through tasks. enumerate(..., start=1) gives each task a user-friendly number starting at one. |
| 121 | `            st.write(` | Begins a Streamlit write call to display one task. |
| 122 | `                f"{index}. {task['name']} [{task['status']}]"` | Uses an f-string to display the task number, task name, and status. |
| 123 | `            )` | Closes the st.write() call. |
| 126 | `# Option 3: Delete Task` | Comment: introduces the Delete Task feature. |
| 127 | `elif choice == "Delete Task":` | Runs this branch when Delete Task is selected. |
| 129 | `    st.subheader("3. Delete Task")` | Displays the Delete Task section heading. |
| 131 | `    if len(tasks) == 0:` | Checks whether there are no tasks to delete. |
| 133 | `        st.info("No tasks available to delete!")` | Displays an informational message when the task list is empty. |
| 135 | `    else:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 137 | `        st.write("Your Tasks:")` | Displays a label before listing tasks that can be deleted. |
| 139 | `        for index, task in enumerate(tasks, start=1):` | Loops through the task list and numbers the displayed items from one. |
| 141 | `            st.write(` | Begins displaying the current task. |
| 142 | `                f"{index}. {task['name']} [{task['status']}]"` | Displays the task number, name, and status using an f-string. |
| 143 | `            )` | Closes the st.write() call. |
| 145 | `        task_number = st.number_input(` | Creates a numeric input for selecting which task to delete. |
| 146 | `            "Enter task number to delete:",` | Sets the prompt shown above the numeric input. |
| 147 | `            min_value=1,` | Prevents the user from entering a number below 1. |
| 148 | `            max_value=len(tasks),` | Prevents the user from entering a number greater than the number of tasks. |
| 149 | `            step=1,` | Sets the numeric input increment to one. |
| 150 | `            key="delete_number"` | Assigns a unique Streamlit widget key to this input. |
| 151 | `        )` | Closes the number_input() call. |
| 153 | `        if st.button("Delete"):` | Checks whether the Delete button was clicked. |
| 155 | `            st.session_state["to_delete"] = task_number - 1` | Stores the selected task's zero-based list index in Streamlit session state. Subtracting one converts the displayed numbering to a Python list index. |
| 156 | `            st.session_state["confirm"] = True` | Sets a session-state flag to indicate that deletion confirmation should be shown. |
| 158 | `        if st.session_state.get("confirm", False):` | Checks the session-state confirmation flag, defaulting to False when the key has not yet been created. |
| 160 | `            selected_index = st.session_state["to_delete"]` | Retrieves the selected task index saved in session state. |
| 162 | `            confirm = st.radio(` | Displays a yes/no radio control to confirm or cancel deletion. |
| 163 | `                f"Are you sure you want to delete '{tasks[selected_index]['name']}'?",` | Builds the confirmation question using the selected task's name. |
| 164 | `                ["yes", "no"],` | Provides the two possible confirmation choices. |
| 165 | `                key="delete_confirm"` | Assigns a stable widget key to the confirmation radio control. |
| 166 | `            )` | Closes the radio() call. |
| 168 | `            if st.button("Confirm Delete"):` | Checks whether the Confirm Delete button was clicked. |
| 170 | `                if confirm == "yes":` | Checks whether the user selected 'yes'. |
| 172 | `                    deleted_task = tasks.pop(selected_index)` | Removes the selected dictionary from tasks and stores the removed task in deleted_task. |
| 174 | `                    save_tasks()` | Saves the list after deletion. |
| 176 | `                    st.success(` | Begins a success-message call. |
| 177 | `                        f"{deleted_task['name']} deleted successfully!"` | Displays which task was deleted successfully. |
| 178 | `                    )` | Closes the success-message call. |
| 180 | `                else:` | Begins the alternative branch when the user did not choose 'yes'. |
| 182 | `                    st.info("Task deletion cancelled!")` | Displays a message that the deletion was cancelled. |
| 184 | `                st.session_state["confirm"] = False` | Resets the confirmation flag so the confirmation prompt is no longer active. |
| 187 | `# Option 4: Mark Task as Completed` | Comment: introduces the Mark Task as Completed feature. |
| 188 | `elif choice == "Mark Task as Completed":` | Runs this branch when the user selects Mark Task as Completed. |
| 190 | `    st.subheader("4. Mark Task as Completed")` | Displays the section heading. |
| 192 | `    if len(tasks) == 0:` | Checks whether the task list is empty. |
| 194 | `        st.info("No tasks available!")` | Displays an informational message if there are no tasks. |
| 196 | `    else:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 198 | `        for index, task in enumerate(tasks, start=1):` | Loops through tasks and numbers them from one for display. |
| 200 | `            st.write(` | Begins displaying one task. |
| 201 | `                f"{index}. {task['name']} [{task['status']}]"` | Displays the task number, name, and current status. |
| 202 | `            )` | Closes the st.write() call. |
| 204 | `        task_number = st.number_input(` | Creates a numeric input for choosing the task to mark completed. |
| 205 | `            "Enter task number to mark as completed:",` | Displays the input prompt. |
| 206 | `            min_value=1,` | Sets the minimum permitted task number to one. |
| 207 | `            max_value=len(tasks),` | Sets the maximum permitted task number to the current number of tasks. |
| 208 | `            step=1,` | Sets the increment to one. |
| 209 | `            key="completed_number"` | Uses a unique widget key for this numeric input. |
| 210 | `        )` | Closes the number_input() call. |
| 212 | `        if st.button("Mark Completed"):` | Checks whether the Mark Completed button was clicked. |
| 214 | `            tasks[task_number - 1]["status"] = "Completed"` | Changes the selected task's status to 'Completed'. The displayed task number is converted to a zero-based list index. |
| 216 | `            save_tasks()` | Saves the changed status to tasks.json. |
| 218 | `            st.success("Task marked as completed!")` | Displays a success message. |
| 221 | `# Option 5: Mark Task as Pending` | Comment: introduces the Mark Task as Pending feature. |
| 222 | `elif choice == "Mark Task as Pending":` | Runs this branch when the user selects Mark Task as Pending. |
| 224 | `    st.subheader("5. Mark Task as Pending")` | Displays the section heading. |
| 226 | `    if len(tasks) == 0:` | Checks whether the task list is empty. |
| 228 | `        st.info("No tasks available!")` | Displays an informational message if no tasks exist. |
| 230 | `    else:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 232 | `        for index, task in enumerate(tasks, start=1):` | Loops through tasks and numbers them from one. |
| 234 | `            st.write(` | Begins displaying one task. |
| 235 | `                f"{index}. {task['name']} [{task['status']}]"` | Displays the task number, name, and status. |
| 236 | `            )` | Closes the st.write() call. |
| 238 | `        task_number = st.number_input(` | Creates a numeric input for selecting the task to return to Pending. |
| 239 | `            "Enter task number to mark as pending:",` | Displays the input prompt. |
| 240 | `            min_value=1,` | Sets the minimum task number to one. |
| 241 | `            max_value=len(tasks),` | Sets the maximum task number to the current number of tasks. |
| 242 | `            step=1,` | Sets the numeric increment to one. |
| 243 | `            key="pending_number"` | Assigns a unique key to this widget. |
| 244 | `        )` | Closes the number_input() call. |
| 246 | `        if st.button("Mark Pending"):` | Checks whether the Mark Pending button was clicked. |
| 248 | `            tasks[task_number - 1]["status"] = "Pending"` | Changes the selected task's status to 'Pending'. |
| 250 | `            save_tasks()` | Saves the changed task status to tasks.json. |
| 252 | `            st.success("Task marked as pending!")` | Displays a success message. |
| 255 | `# Option 6: Search Task` | Comment: introduces the Search Task feature. |
| 256 | `elif choice == "Search Task":` | Runs this branch when Search Task is selected. |
| 258 | `    st.subheader("6. Search Task")` | Displays the Search Task section heading. |
| 260 | `    if len(tasks) == 0:` | Checks whether the task list is empty. |
| 262 | `        st.info("No tasks available to search!")` | Displays an informational message if there are no tasks to search. |
| 264 | `    else:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 266 | `        search_name = st.text_input(` | Creates a text input for the search term. |
| 267 | `            "Enter task name to search:"` | Sets the prompt shown in that text input. |
| 268 | `        )` | Closes the text_input() call. |
| 270 | `        if st.button("Search"):` | Checks whether the Search button was clicked. |
| 272 | `            search_name = search_name.strip()` | Removes leading and trailing whitespace from the search term. |
| 274 | `            found_tasks = []` | Creates an empty list that will collect matching tasks and their displayed numbers. |
| 276 | `            for index, task in enumerate(tasks, start=1):` | Loops through the task list and numbers items starting at one. |
| 278 | `                if search_name.lower() in task["name"].lower():` | Checks whether the lowercase search text occurs anywhere inside the lowercase task name. This makes the search case-insensitive and allows partial matches. |
| 280 | `                    found_tasks.append((index, task))` | Adds a tuple containing the displayed task number and task dictionary to found_tasks when a match is found. |
| 282 | `            if len(found_tasks) > 0:` | Checks whether at least one matching task was found. |
| 284 | `                st.write("Search Results:")` | Displays a heading for the search results. |
| 286 | `                for index, task in found_tasks:` | Loops through the matching task-number/task pairs. |
| 288 | `                    st.write(` | Begins displaying a matching task. |
| 289 | `                        f"{index}. {task['name']} [{task['status']}]"` | Displays its number, name, and status. |
| 290 | `                    )` | Closes the st.write() call. |
| 292 | `            else:` | This line is part of the surrounding Python statement or block; its indentation determines which condition, loop, function, or branch it belongs to. |
| 294 | `                st.info("No matching tasks found!")` | Displays an informational message when the search finds no matches. |
| 297 | `# Option 7: Exit` | Comment: introduces the Exit menu option. |
| 298 | `elif choice == "Exit":` | Runs this branch when Exit is selected. |
| 300 | `    st.success("Thank you for using To-Do List Manager!")` | Displays a thank-you message. In this Streamlit app, this does not shut down the server; it only displays the message. |

## Important implementation notes
- `save_tasks()` is the only user-defined function in the supplied source code.
- The source defines no user-created classes.
- `tasks` is a list; each current-format item is a dictionary.
- `tasks.json` is read when the app starts and rewritten when data changes.
- Streamlit reruns the script when a widget interaction occurs. `st.session_state` is used to retain the delete-confirmation selection across reruns.
- The source converts old string entries into dictionaries, then saves the converted list.
- The Exit option displays a message; it does not stop the Streamlit process.
- The current code assumes `tasks.json` contains valid JSON and that each dictionary has `name` and `status` keys.