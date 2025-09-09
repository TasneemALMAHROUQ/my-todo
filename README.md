# Todo App - useState Only

A tiny, clean **Todo App** built with **React** using only the **useState** hook.  
This project is designed for absolute beginners to practice controlled inputs, immutable updates, list rendering, and basic counters.

---

## Features

- Add new tasks using a controlled input.
- Toggle task status (Active / Done) with a checkbox.
- Delete tasks.
- Counters: **Total**, **Active**, **Done**.
- Simple, modern styling with animations.
- Footer credit: **By Tasneem**.

---

## How It Works

### State Hooks

1. `todos` → Array of todo objects `{ id, title, done }`  
   - Added, toggled, and deleted **immutably** using `map` and `filter`.
2. `newTitle` → Controlled input value.
3. `nextId` → Unique number for each new task.

### Add a Task

- User types in input → `newTitle` updates.
- On submit:
  - Creates a new todo object.
  - Adds it to the top of `todos` immutably: `setTodos(prev => [newTodo, ...prev])`.
  - Clears the input and increments `nextId`.

### Toggle & Delete

- **Toggle:**  
  ```js
  setTodos(prev => prev.map(t => t.id === id ? { ...t, done: !t.done } : t))
  Delete:

setTodos(prev => prev.filter(t => t.id !== id))


Using immutable updates ensures React re-renders predictably and prevents bugs.

Counters

Total → todos.length

Active → todos.filter(t => !t.done).length

Done → todos.filter(t => t.done).length

Derived values are calculated on each render; they are not stored in state.

Styling

Modern neumorphism with gradient background.

Hover and active animations on buttons and list items.

Checkbox animation when marking done.

Footer credit: By Tasneem.

How to Run

Clone the repository:

git clone <YOUR_REPO_URL>
cd my-todo


Install dependencies:

npm install


Start the development server:

npm run dev


Open the URL shown in the terminal (usually http://localhost:5173).
  

  ## Demo Video

Watch a short demo of the app in action:

[Click here to watch the video](https://drive.google.com/file/d/12bR5nmiRHJG4KXoe8U4-uzRGkgm3SDuQ/view?usp=sharing)




Author

Tasneem Almahrouq