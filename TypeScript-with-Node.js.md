## 🛠 **1. Setting Up TypeScript in Node.js** 🎯  

Before writing TypeScript in Node.js, we need to **set up the environment**.  
Follow these simple steps! 🚀  

### 📌 **Step 1: Install Node.js**  
Make sure you have **Node.js** installed.  
Check if you have it by running:  
```sh
node -v
```
If you don’t have Node.js, download it from [nodejs.org](https://nodejs.org/).  

---

### 📌 **Step 2: Create a New Project Folder**  
Let's create a project folder and **navigate into it**:  
```sh
mkdir my-typescript-node-app
cd my-typescript-node-app
```

---

### 📌 **Step 3: Initialize a New Node.js Project**  
Run this command to create a `package.json` file:  
```sh
npm init -y
```

📜 This file **stores project information** and dependencies.  

---

### 📌 **Step 4: Install TypeScript**  
Now, install TypeScript and the required Node.js types:  
```sh
npm install --save-dev typescript @types/node
```

---

### 📌 **Step 5: Create a `tsconfig.json` File**  
Run this command to generate a TypeScript configuration file:  
```sh
npx tsc --init
```
It creates a `tsconfig.json` file. Open it and update these settings:  
```json
{
  "compilerOptions": {
    "outDir": "./dist",   
    "rootDir": "./src",   
    "strict": true        
  }
}
```
🎯 **Why?**  
✔ `outDir`: Compiled JavaScript files go to the `dist` folder.  
✔ `rootDir`: TypeScript files stay in the `src` folder.  
✔ `strict`: Enables best TypeScript practices.  

---

### 📌 **Step 6: Create a `src` Folder and an Entry File**  
```sh
mkdir src
touch src/index.ts
```

Now open `src/index.ts` and write:  
```typescript
console.log("Hello, TypeScript with Node.js! 🚀");
```

---

## 🎯 **2. Running TypeScript in Node.js**  

### 📌 **Step 1: Compile TypeScript**  
Run this command to convert TypeScript into JavaScript:  
```sh
npx tsc
```
It creates a `dist` folder with compiled JavaScript files.  

---

### 📌 **Step 2: Run the Compiled JavaScript File**  
Now run the JavaScript file using Node.js:  
```sh
node dist/index.js
```
🎉 **Output:**  
```
Hello, TypeScript with Node.js! 🚀
```

---

## 🏗 **3. Writing TypeScript Code for Node.js**  

### 📌 **Using TypeScript Features in Node.js**  
Now, let’s use TypeScript to create a simple **math utility module**.  

🔹 **Create a new file** `src/mathUtils.ts`:  
```typescript
export function add(a: number, b: number): number {
    return a + b;
}

export function subtract(a: number, b: number): number {
    return a - b;
}
```

🔹 **Use it in `src/index.ts`**:  
```typescript
import { add, subtract } from "./mathUtils";

console.log("Add:", add(10, 5)); // 15
console.log("Subtract:", subtract(10, 5)); // 5
```

Run the following to compile and execute the code:  
```sh
npx tsc
node dist/index.js
```

🎉 **Output:**  
```
Add: 15
Subtract: 5
```

---

## 🔥 **4. Using `nodemon` for Auto-Compilation**  
Instead of manually compiling, use `nodemon` to **auto-restart** when files change!  

### 📌 **Step 1: Install `ts-node` and `nodemon`**  
```sh
npm install --save-dev ts-node nodemon
```

### 📌 **Step 2: Create a `nodemon.json` File**  
```json
{
  "watch": ["src"],
  "ext": "ts",
  "exec": "ts-node ./src/index.ts"
}
```

### 📌 **Step 3: Run the App with `nodemon`**  
```sh
npx nodemon
```
Now, whenever you change a TypeScript file, **it automatically updates!** 🚀  

---

## 🏆 **5. Using Node.js Modules in TypeScript**  

### 📌 **Importing Built-in Modules**  
Node.js comes with built-in modules like `fs` (file system) and `http`.  

🔹 **Example: Read a File in TypeScript**  
```typescript
import * as fs from "fs";

fs.readFile("src/sample.txt", "utf8", (err, data) => {
    if (err) {
        console.error("Error reading file:", err);
        return;
    }
    console.log("File content:", data);
});
```

🔹 **Example: Create an HTTP Server**  
```typescript
import * as http from "http";

const server = http.createServer((req, res) => {
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("Hello, TypeScript with Node.js! 🚀");
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000/");
});
```
Run this and visit `http://localhost:3000/` in your browser! 🌍  

---

## 🚀 **6. Using Third-Party Packages with TypeScript**  

Let’s install and use **Express.js**, a popular web framework for Node.js.  

### 📌 **Step 1: Install Express and Its Types**  
```sh
npm install express
npm install --save-dev @types/express
```

### 📌 **Step 2: Create an Express Server**  
🔹 **Create `src/server.ts`**  
```typescript
import express from "express";

const app = express();
const port = 3000;

app.get("/", (req, res) => {
    res.send("Hello, TypeScript with Express.js! 🚀");
});

app.listen(port, () => {
    console.log(`Server running at http://localhost:${port}/`);
});
```

### 📌 **Step 3: Run the Server**  
```sh
npx ts-node src/server.ts
```
Now, visit **http://localhost:3000/** and see your Express app in action! 🎉  

