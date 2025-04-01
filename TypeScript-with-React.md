## 🛠 **1. Setting Up a React Project with TypeScript** 🎯  

Before we write any code, we need to **set up our environment**.  

### 📌 **Step 1: Install Node.js**  
Make sure you have **Node.js** installed.  
Check by running:  
```sh
node -v
```
If you don’t have it, download it from [nodejs.org](https://nodejs.org/).  

---

### 📌 **Step 2: Create a React App with TypeScript**  
Run the following command to create a **React project** with TypeScript:  
```sh
npx create-react-app my-typescript-app --template typescript
```
📜 This command creates a project with TypeScript already configured!  

---

### 📌 **Step 3: Navigate into Your Project**  
```sh
cd my-typescript-app
```

---

### 📌 **Step 4: Start the Development Server**  
```sh
npm start
```
🎉 Your React app is running at **http://localhost:3000/**  

---

## 🎨 **2. Understanding TypeScript in React**  

Now, let’s explore TypeScript in React!  

### 📌 **React Component in TypeScript (Basic Example)**  
Open `src/App.tsx` and modify it:  

```tsx
import React from "react";

const App: React.FC = () => {
  return (
    <div>
      <h1>🚀 Hello, TypeScript with React!</h1>
    </div>
  );
};

export default App;
```
🎯 **Key Takeaways:**  
✔ `React.FC` → Stands for **Function Component**  
✔ We use **TypeScript types** for safer code!  

---

## 🏗 **3. TypeScript Props in React**  

Props are like **ingredients** 🥕 in a recipe. They pass data into components!  

### 📌 **Step 1: Create a New Component**  
Create `src/components/Greeting.tsx`:  

```tsx
import React from "react";

interface GreetingProps {
  name: string;
}

const Greeting: React.FC<GreetingProps> = ({ name }) => {
  return <h2>👋 Hello, {name}!</h2>;
};

export default Greeting;
```
✔ `interface GreetingProps` → Defines **the structure of props**  
✔ `name: string` → Says **name must be a string**  

---

### 📌 **Step 2: Use the Component in `App.tsx`**  

Modify `App.tsx`:  

```tsx
import React from "react";
import Greeting from "./components/Greeting";

const App: React.FC = () => {
  return (
    <div>
      <h1>🚀 Hello, TypeScript with React!</h1>
      <Greeting name="Lucy Berry" />
    </div>
  );
};

export default App;
```
🎉 **Now the app displays:**  
```
🚀 Hello, TypeScript with React!
👋 Hello, Lucy Berry!
```

---

## 🔄 **4. Using State in TypeScript**  

State is like a **storage box** 📦 that holds changing data!  

### 📌 **Step 1: Create a Counter Component**  
Create `src/components/Counter.tsx`:  

```tsx
import React, { useState } from "react";

const Counter: React.FC = () => {
  const [count, setCount] = useState<number>(0);

  return (
    <div>
      <h2>🔥 Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>➕ Increase</button>
      <button onClick={() => setCount(count - 1)}>➖ Decrease</button>
    </div>
  );
};

export default Counter;
```
✔ `useState<number>(0)` → Ensures **count is always a number**  

---

### 📌 **Step 2: Use the Counter in `App.tsx`**  
Modify `App.tsx`:  

```tsx
import React from "react";
import Greeting from "./components/Greeting";
import Counter from "./components/Counter";

const App: React.FC = () => {
  return (
    <div>
      <h1>🚀 Hello, TypeScript with React!</h1>
      <Greeting name="Lucy Berry" />
      <Counter />
    </div>
  );
};

export default App;
```
🎉 Now your app has a **working counter**! 🚀  

---

## 🔗 **5. TypeScript with Events in React**  

Handling events in TypeScript is **super easy!**  

### 📌 **Example: Handling Button Click Events**  
Modify `Counter.tsx`:  

```tsx
const handleReset = (event: React.MouseEvent<HTMLButtonElement>) => {
  setCount(0);
};
```
✔ `React.MouseEvent<HTMLButtonElement>` → Ensures **event is valid**  

---

## 🛠 **6. TypeScript with useEffect Hook**  

The `useEffect` hook is like an **automatic machine** 🤖 that runs code at specific times!  

### 📌 **Example: Show Alert When Count Changes**  
Modify `Counter.tsx`:  

```tsx
import React, { useState, useEffect } from "react";

const Counter: React.FC = () => {
  const [count, setCount] = useState<number>(0);

  useEffect(() => {
    alert(`Count changed to: ${count}`);
  }, [count]);

  return (
    <div>
      <h2>🔥 Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>➕ Increase</button>
      <button onClick={() => setCount(count - 1)}>➖ Decrease</button>
    </div>
  );
};

export default Counter;
```
🎉 Now, an **alert appears** every time the count changes!  

---

## 🏆 **7. TypeScript with React Forms**  

Forms help **users enter data** 📋!  

### 📌 **Example: Simple Input Form**  
Create `src/components/Form.tsx`:  

```tsx
import React, { useState } from "react";

const Form: React.FC = () => {
  const [text, setText] = useState<string>("");

  const handleChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    setText(event.target.value);
  };

  return (
    <div>
      <input type="text" value={text} onChange={handleChange} />
      <p>💬 You typed: {text}</p>
    </div>
  );
};

export default Form;
```
✔ `React.ChangeEvent<HTMLInputElement>` → Ensures **correct event type**  

---

## 🔥 **8. Best Practices for TypeScript in React**  

| ✅ Best Practice | 📌 Why? |
|-----------------|--------|
| **Use Type Annotations** | Prevents errors and makes code clearer. |
| **Use `interface` for Props** | Improves component reusability. |
| **Use `React.FC`** | Helps with function components. |
| **Use Strict Types** | Enforces better coding habits. |

