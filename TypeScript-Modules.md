## 🏆 **Why Use TypeScript Modules?**  

Imagine you are **building a big LEGO house**. If you put **all** your LEGO bricks into **one huge pile**, it becomes **messy** and **hard to find things**. 🏗️  

Instead, if you **organize bricks into separate boxes** (doors, walls, windows, etc.), it becomes **much easier** to build! 🚪🏠  

Similarly, **TypeScript Modules** allow us to **break large programs into smaller files** and **reuse code efficiently**!  

---

## 🏛️ **1. What is a Module?**  

A **module** is just a **file** that contains some code.  
Each module can **export** its code so other modules can **import** and use it.  

---

## 🎯 **2. Creating and Exporting a Module**  

Let's create a simple module for **math functions**.  

### 📌 **Step 1: Create `math.ts`**  
```typescript
// math.ts
export function add(a: number, b: number): number {
  return a + b;
}

export function subtract(a: number, b: number): number {
  return a - b;
}
```

✅ **Explanation:**  
- `export` allows these functions to be **used in other files**.  
- This module is now like **a toolbox** with some math tools! 🔧  

---

## 🎯 **3. Importing a Module**  

Now, let’s **use** the math module in another file.  

### 📌 **Step 2: Create `app.ts`**  
```typescript
import { add, subtract } from "./math"; // Importing the functions

console.log(add(5, 3));      // ✅ Output: 8
console.log(subtract(10, 4)); // ✅ Output: 6
```

✅ **Explanation:**  
- `import { add, subtract } from "./math";` brings in the exported functions.  
- Now, we can use `add(5, 3)` and `subtract(10, 4)`.  

---

## 🎯 **4. Exporting Everything (`export *`)**  

If you want to **export all functions at once**, you can use `export *`.  

### 📌 **math.ts (Updated)**
```typescript
export function add(a: number, b: number): number {
  return a + b;
}

export function subtract(a: number, b: number): number {
  return a - b;
}
```

### 📌 **Step 3: Import Everything in `app.ts`**
```typescript
import * as MathTools from "./math"; // Import everything as MathTools

console.log(MathTools.add(2, 2));     // ✅ Output: 4
console.log(MathTools.subtract(7, 3)); // ✅ Output: 4
```

✅ **Explanation:**  
- `import * as MathTools` brings in **everything** from `math.ts`.  
- Now, we use `MathTools.add()` and `MathTools.subtract()`.  

---

## 🎯 **5. Default Exports (`export default`)**  

Sometimes, a module has **only one main function or class**. In that case, we use **`export default`**.  

### 📌 **math.ts (Using Default Export)**  
```typescript
export default function multiply(a: number, b: number): number {
  return a * b;
}
```

### 📌 **Step 4: Import Default in `app.ts`**  
```typescript
import multiply from "./math"; // No curly braces needed for default import

console.log(multiply(3, 4)); // ✅ Output: 12
```

✅ **Explanation:**  
- `export default` allows importing **without curly braces `{}`**.  
- We can name the function anything when importing.  

---

## 🎯 **6. Organizing Large Projects with Modules**  

Imagine we’re building a **car factory** 🚗🏭. We can split code into **different modules**:  

```
/car-factory
│── engine.ts
│── wheels.ts
│── car.ts
│── main.ts
```

### 📌 **engine.ts**  
```typescript
export function startEngine() {
  console.log("Engine started! 🚗💨");
}
```

### 📌 **wheels.ts**  
```typescript
export function rotateWheels() {
  console.log("Wheels are rotating! 🔄");
}
```

### 📌 **car.ts**  
```typescript
import { startEngine } from "./engine";
import { rotateWheels } from "./wheels";

export function driveCar() {
  startEngine();
  rotateWheels();
  console.log("Car is moving! 🚘");
}
```

### 📌 **main.ts**  
```typescript
import { driveCar } from "./car";

driveCar(); // ✅ Output: Engine started! Wheels are rotating! Car is moving!
```

✅ **Explanation:**  
- `car.ts` **imports** `engine.ts` and `wheels.ts`.  
- `main.ts` only **needs to call** `driveCar()`.  
- Our project is now **clean and organized**!  

---

## 🎯 **7. Importing Modules in HTML (For Browser Use)**  

If using TypeScript in the **browser**, we must set `type="module"` in the `<script>` tag.  

### 📌 **index.html**  
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>TypeScript Modules</title>
</head>
<body>
    <script type="module" src="dist/app.js"></script> <!-- Use compiled JavaScript file -->
</body>
</html>
```

✅ **Explanation:**  
- TypeScript files **must be compiled to JavaScript** (`dist/app.js`).  
- `type="module"` ensures the browser **treats JavaScript files as modules**.  

---

## 🚀 **Final Summary**  

| Feature | Description |
|---------|------------|
| `export` | Makes functions, classes, or variables available for other files. |
| `import { ... }` | Used to bring in specific exports. |
| `export *` | Exports everything from a module. |
| `import * as Name` | Imports all module contents under a namespace. |
| `export default` | Used for modules with one main function or class. |
| `import defaultName from` | Imports a default export. |

