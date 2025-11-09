# To-do-list
I'm excited to share my third project from the CodSoft Python Development Internship!0


tasks = []

def display_menu():
    print("\n===== To-Do List Application =====")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Update Task")
    print("4. Delete Task")
    print("5. Exit")

def add_task():
    task = input("Enter task: ")
    tasks.append(task)
    print("Task added successfully!")

def view_tasks():
    if tasks:
        print("\nTasks:")
        for index, task in enumerate(tasks, start=1):
            print(f"{index}. {task}")
    else:
        print("No tasks added yet.")

def update_task():
    view_tasks()
    if tasks:
        index = int(input("Enter task number to update: ")) - 1
        if 0 <= index < len(tasks):
            new_task = input("Enter new task: ")
            tasks[index] = new_task
            print("Task updated successfully!")
        else:
            print("Invalid task number.")
    else:
        print("No tasks added yet.")

def delete_task():
    view_tasks()
    if tasks:
        index = int(input("Enter task number to delete: ")) - 1
        if 0 <= index < len(tasks):
            del tasks[index]
            print("Task deleted successfully!")
        else:
            print("Invalid task number.")
    else:
        print("No tasks added yet.")

while True:
    display_menu()
    choice = input("Enter your choice: ")

    if choice == '1':
        add_task()
    elif choice == '2':
        view_tasks()
    elif choice == '3':
        update_task()
    elif choice == '4':
        delete_task()
    elif choice == '5':
        print("Exiting the To-Do List Application. Goodbye!")
        break
    else:
        print("Invalid choice. Please try again.")tasks = []

def display_menu():
    print("\n===== To-Do List Application =====")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Update Task")
    print("4. Delete Task")
    print("5. Exit")

def add_task():
    task = input("Enter task: ")
    tasks.append(task)
    print("Task added successfully!")

def view_tasks():
    if tasks:
        print("\nTasks:")
        for index, task in enumerate(tasks, start=1):
            print(f"{index}. {task}")
    else:
        print("No tasks added yet.")

def update_task():
    view_tasks()
    if tasks:
        index = int(input("Enter task number to update: ")) - 1
        if 0 <= index < len(tasks):
            new_task = input("Enter new task: ")
            tasks[index] = new_task
            print("Task updated successfully!")
        else:
            print("Invalid task number.")
    else:
        print("No tasks added yet.")

def delete_task():
    view_tasks()
    if tasks:
        index = int(input("Enter task number to delete: ")) - 1
        if 0 <= index < len(tasks):
            del tasks[index]
            print("Task deleted successfully!")
        else:
            print("Invalid task number.")
    else:
        print("No tasks added yet.")

while True:
    display_menu()
    choice = input("Enter your choice: ")

    if choice == '1':
        add_task()
    elif choice == '2':
        view_tasks()
    elif choice == '3':
        update_task()
    elif choice == '4':
        delete_task()
    elif choice == '5':
        print("Exiting the To-Do List Application. Goodbye!")
        break
    else:
        print("Invalid choice. Please try again.")
