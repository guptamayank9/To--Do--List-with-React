# 📝 To-Do List App (React)

A simple and interactive **To-Do List Application** built using **React**.
This project helps in understanding **CRUD operations**, **React Hooks**, and dynamic UI rendering.

---

# 🚀 Features

* ➕ Add new tasks
* ❌ Delete tasks
* 📋 Display list of tasks
* ⚡ Real-time UI update
* 🧠 State management using hooks

---

# 🛠️ Tech Stack

* React (Vite)
* JavaScript (ES6)
* Tailwind CSS (for styling)

---

# ⚙️ Installation & Setup

```bash
# Clone the repository
git clone https://github.com/guptamayank9/To--Do--List-with-React.git

# Go to project folder
cd To--Do--List-with-React

# Install dependencies
npm install

# Run project
npm run dev
```

---

# 🧠 How It Works (ToDo.jsx)

## 🔹 State (useState)

```js
const [todos, setTodos] = useState([]);
const [input, setInput] = useState("");
```

* `todos` → stores all tasks
* `input` → stores current input value

---

## 🔹 Add Task Function

```js
const addTodo = () => {
  setTodos([...todos, input]);
  setInput("");
}
```

👉 Adds new task to list and clears input

---

## 🔹 Delete Task

```js
const deleteTodo = (index) => {
  const newTodos = todos.filter((_, i) => i !== index);
  setTodos(newTodos);
}
```

👉 Removes task from list

---

## 🔹 Rendering List

```jsx
{todos.map((todo, index) => (
  <li key={index}>
    {todo}
  </li>
))}
```

👉 Displays all tasks dynamically ([GitHub][1])

---

# 🔄 Flow of App

1. User types task
2. Clicks "Add"
3. Task stored in state
4. UI updates automatically
5. User can delete task

---

# 📚 Concepts Used

* useState hook
* Event handling
* Array methods (map, filter)
* Dynamic rendering
* Component structure

---

# 🧠 What I Learned

* CRUD operations in React
* Managing multiple states
* Updating UI dynamically
* Writing clean component logic

---

# 🔮 Future Improvements

* Add edit feature
* Add local storage
* Add completed task toggle
* Add filters (All / Completed)

---

# 👨‍💻 Author

**Mayank Gupta**

---

# ⭐ Notes

This project is built for learning React and practicing real-world logic.

[1]: https://github.com/topics/todolist-react?utm_source=chatgpt.com "todolist-react · GitHub Topics"
