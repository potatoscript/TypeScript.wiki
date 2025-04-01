# 🚨 **1. Common TypeScript Errors**  

Before we fix errors, let’s understand **the 3 main types** of errors in TypeScript:  

| 🛑 Error Type | ⚡ Meaning | 🛠 Example |
|--------------|----------|-----------|
| **Syntax Error** 📝 | You wrote something that TypeScript **doesn’t understand**. | `let 123name = "Lucy";` ❌ (Variable names **can’t start with numbers**.) |
| **Type Error** 🎭 | You used the **wrong type** for a value. | `let age: number = "twenty";` ❌ (TypeScript **expects a number, not a string**.) |
| **Runtime Error** 💥 | The code runs but **crashes** due to logic mistakes. | `let arr = [1, 2, 3]; console.log(arr[10]);` ❌ (Array index **doesn’t exist**.) |

---

# 🔍 **2. Finding Errors in TypeScript**  

## 🛠 **Method 1: Using TypeScript Compiler (tsc)**  
The TypeScript compiler (`tsc`) helps **catch errors before running the code**.  

### 📌 **Example**: Type Mismatch  
```typescript
let username: string = 123; // ❌ Error: Type 'number' is not assignable to type 'string'
```
### ✅ **Fix**: Change `123` to a string  
```typescript
let username: string = "Lucy"; // ✅ No error
```

### 📌 **Run the Compiler to Find Errors**  
```sh
tsc script.ts
```
✅ **This will show error messages if something is wrong!**  

---

## 🛠 **Method 2: Debugging with `console.log()`**  
The easiest way to debug is to **print values** using `console.log()`.  

### 📌 **Example: Debugging a Function**  
```typescript
function addNumbers(a: number, b: number): number {
    console.log("a:", a); // ✅ Check value of `a`
    console.log("b:", b); // ✅ Check value of `b`
    return a + b;
}

console.log(addNumbers(5, "10")); // ❌ Error: Argument of type 'string' is not assignable to parameter of type 'number'
```
✅ **Fix**: Make sure both `a` and `b` are numbers before calling the function.  

---

## 🛠 **Method 3: Using `try...catch` for Errors**  
Some errors happen **only when running the code**. We can **catch** these errors using `try...catch`.  

### 📌 **Example: Handling Errors**  
```typescript
try {
    let json = '{"name": "Lucy", "age": "twenty"}'; // Invalid JSON
    let user = JSON.parse(json); // ❌ Error if `age` should be a number
    console.log(user.name.toUpperCase()); 
} catch (error) {
    console.error("Error:", error); // ✅ Catches and logs the error instead of crashing
}
```

---

# 🛠 **3. Debugging in Visual Studio Code (VS Code)**  

## 🎯 **Step 1: Open Debugging Panel**  
1️⃣ Open **VS Code** 🏗  
2️⃣ Click **Run & Debug** ▶️  
3️⃣ Click **"Run and Debug"**  

---

## 🎯 **Step 2: Set Breakpoints** 🛑  
Breakpoints **pause the code** so you can check values step by step.  

### 📌 **How to Set a Breakpoint**  
1️⃣ Open your TypeScript file (`script.ts`).  
2️⃣ Click **on the left side of the line number**.  
3️⃣ A **red dot 🔴** will appear → This is a **breakpoint**!  

---

## 🎯 **Step 3: Start Debugging**  
1️⃣ Click **F5** (Run Debugging) 🔥  
2️⃣ Hover over variables **to see their values** 🧐  
3️⃣ Use the **Debug Console** to run commands  

---

# 🔥 **4. Debugging TypeScript in the Browser**  

## 🎯 **Step 1: Open Developer Tools**  
1️⃣ Open **Google Chrome** 🌍  
2️⃣ Press **F12** or **Right-click → Inspect**  
3️⃣ Go to **"Console"**  

---

## 🎯 **Step 2: Check for Errors**  
Look for **red error messages** ❌ in the console.  

### 📌 **Example: Checking Console Errors**  
```typescript
console.log("Script started...");
let button = document.getElementById("submitButton");
console.log("Button:", button); // ✅ Check if the button exists
button.addEventListener("click", () => {
    console.log("Button clicked!"); // ✅ Check if event works
});
```
✅ **If `button` is `null`, the element is missing from the HTML!**  

---

# 📌 **5. Debugging with Source Maps**  

TypeScript **compiles to JavaScript**, but debugging JavaScript is hard.  
**Source Maps** help you debug the **original TypeScript file** instead!  

### 📝 **Enable Source Maps in `tsconfig.json`**  
```json
{
    "compilerOptions": {
        "sourceMap": true
    }
}
```
✅ **Now, you can see TypeScript code in the browser debugger!**  

---

# 🎯 **6. Debugging TypeScript with Node.js**  

## 🛠 **Method 1: Use Node.js Debugger**  
Run TypeScript with the **Node.js debugger**:  
```sh
node --inspect script.js
```
✅ **Now, open Chrome and go to** `chrome://inspect` 🔍  

---

# 🎯 **7. Debugging in Webpack Projects**  

If you’re using **Webpack**, enable **devtool** for debugging:  

### 📌 **webpack.config.js**  
```js
module.exports = {
    devtool: "source-map"
};
```
✅ **Now, Webpack creates source maps for TypeScript debugging!**  

---

# 🚀 **Final Summary**  

| 🛠 Debugging Method | 📌 How It Helps |
|-------------------|---------------|
| `tsc` Compiler 🚀 | Finds syntax and type errors before running the code. |
| `console.log()` 📜 | Prints values to check what’s happening. |
| `try...catch` 🛡 | Prevents code from crashing due to unexpected errors. |
| VS Code Debugger 🛑 | Lets you set breakpoints and step through the code. |
| Chrome DevTools 🌐 | Debugs TypeScript in the browser. |
| Source Maps 🗺 | Allows debugging in TypeScript instead of compiled JavaScript. |

