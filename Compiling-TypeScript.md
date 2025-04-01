## 🏆 **Why Do We Need to Compile TypeScript?**  

Imagine you are writing a **letter to your friend in your own secret language** 📝🔐.  
But your friend only understands **English**!  

To make sure your friend can read it, you need a **translator** to convert your letter into English. 🌍  

Similarly, **browsers and Node.js do not understand TypeScript**!  
We need to use the **TypeScript Compiler (`tsc`)** to **translate** (`compile`) TypeScript into JavaScript!  

---

## 🔧 **1. Setting Up TypeScript Compiler (`tsc`)**  

Before we start compiling, let’s **make sure TypeScript is installed** on your computer.  

### 📌 **Step 1: Install TypeScript**  
Open a terminal and type:  
```sh
npm install -g typescript
```
✅ **This installs TypeScript globally**, so you can use it anywhere!  

---

## 🎯 **2. Writing Our First TypeScript File**  

Let's create a simple **TypeScript program**.  

### 📌 **Step 2: Create a `hello.ts` File**  
```typescript
let message: string = "Hello, TypeScript!";
console.log(message);
```

✅ **Explanation:**  
- `let message: string = "Hello, TypeScript!";` → This is TypeScript syntax!  
- `console.log(message);` → This prints the message to the console.  

---

## 🎯 **3. Compiling TypeScript to JavaScript**  

Now, let’s **compile our TypeScript file** into JavaScript!  

### 📌 **Step 3: Run the Compiler**  
```sh
tsc hello.ts
```
✅ This generates a new file: **`hello.js`** 🎉  

---

## 🎯 **4. Checking the Output (`hello.js`)**  

After running `tsc`, you’ll see a new JavaScript file:  

```javascript
var message = "Hello, TypeScript!";
console.log(message);
```

✅ **Notice:**  
- The TypeScript **type annotations (`: string`) are gone**!  
- This is now **plain JavaScript** that browsers can understand! 🌍  

---

## 🎯 **5. Running the Compiled JavaScript**  

Now, let's **run the JavaScript file**!  

### 📌 **Step 4: Execute `hello.js` in Node.js**  
```sh
node hello.js
```
✅ **Output:**  
```sh
Hello, TypeScript!
```

🎉 **Congratulations!** You just compiled and executed your first TypeScript program!  

---

## 🔧 **6. Compiling with TypeScript Configuration (`tsconfig.json`)**  

Instead of running `tsc` on every file, we can use a **TypeScript configuration file (`tsconfig.json`)** to manage compilation settings.  

### 📌 **Step 5: Create `tsconfig.json`**  
```json
{
  "compilerOptions": {
    "target": "ES6",  
    "outDir": "dist",
    "strict": true
  },
  "include": ["src"]
}
```

✅ **Explanation:**  
- `"target": "ES6"` → Compiles to modern JavaScript (`ES6`).  
- `"outDir": "dist"` → Outputs compiled JavaScript into the `dist` folder.  
- `"strict": true` → Enables **strict type checking** for better code quality.  
- `"include": ["src"]` → Only compiles TypeScript files inside the `src` folder.  

---

## 🎯 **7. Using `tsc` with `tsconfig.json`**  

Now, instead of compiling each file manually, just run:  

```sh
tsc
```
✅ This automatically compiles **all** TypeScript files in the `src` folder and puts the output in `dist`! 🚀  

---

## 🎯 **8. Watching for Changes (`tsc --watch`)**  

Wouldn’t it be great if TypeScript **automatically compiled** files when we save them?  

### 📌 **Step 6: Use Watch Mode**  
```sh
tsc --watch
```
✅ Now, every time you **save** a TypeScript file, it will **automatically recompile!** 🔄  

