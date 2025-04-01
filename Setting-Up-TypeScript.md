## ⚙️ **Setting Up TypeScript** ⚙️


### 🛠️ **What Do You Need?**

To start using TypeScript, you need three things:

1. ✅ **Node.js** – A special tool that helps run JavaScript and TypeScript.  
2. ✅ **TypeScript Compiler** – A tool that converts TypeScript into JavaScript.  
3. ✅ **Text Editor** – A program to write your code (like Visual Studio Code).

---

### 📚 **Step 1: Install Node.js**

👉 **What is Node.js?**

- Node.js allows us to run JavaScript (and TypeScript) **outside the browser**. It’s like having a little computer that runs JavaScript code.
- TypeScript needs Node.js to work properly.

#### 📝 **How to Install Node.js:**

1. **Go to the Node.js Website:**  
   Open [https://nodejs.org/](https://nodejs.org/) in your browser.

2. **Download Node.js:**  
   Click the big green button to download the **LTS (Long-Term Support)** version. ✅  
   ![Node.js Download](https://nodejs.org/static/images/logos/nodejs-new-pantone-black.svg)

3. **Install Node.js:**  
   - Run the downloaded file and follow the instructions.
   - Keep clicking “Next” until the installation is complete. 🎯

4. **Check if Node.js is Installed:**

   Open **Command Prompt** (Windows) or **Terminal** (Mac/Linux) and type:
   ```bash
   node -v
   ```

   You should see the version number, which means Node.js is ready! 🎉
   ```
   v18.16.0 (example version)
   ```

---

### 📦 **Step 2: Install TypeScript**

👉 **What is TypeScript Compiler?**

- TypeScript code needs to be converted into **JavaScript** before it can run in the browser. This is called **compiling**.  
- We use the **TypeScript Compiler (tsc)** to do this. It translates TypeScript (`.ts` files) into JavaScript (`.js` files).

#### 📝 **How to Install TypeScript:**

1. **Open Command Prompt/Terminal:**
   - On **Windows**, press `Win + R`, type `cmd`, and hit Enter.  
   - On **Mac/Linux**, open **Terminal** from Applications.

2. **Type the Command to Install TypeScript:**
   ```bash
   npm install -g typescript
   ```

   - `npm` stands for **Node Package Manager**.
   - `-g` means we are installing TypeScript globally (available everywhere).

3. **Check if TypeScript is Installed:**
   ```bash
   tsc -v
   ```

   You should see something like this:
   ```
   Version 5.1.6
   ```

✅ **Great!** Now TypeScript is ready to go! 🎉

---

### ✏️ **Step 3: Install Visual Studio Code (VSCode)**

👉 **Why VSCode?**

- **Visual Studio Code (VSCode)** is a free, easy-to-use, and powerful code editor.
- It understands TypeScript and even helps catch errors while you type! 🧠

#### 📝 **How to Install VSCode:**

1. **Go to the VSCode Website:**  
   Open [https://code.visualstudio.com/](https://code.visualstudio.com/) in your browser.

2. **Download VSCode:**  
   Click the blue “Download” button and choose your operating system (Windows, Mac, or Linux). ✅  
   ![VSCode Icon](https://code.visualstudio.com/assets/images/code-stable.png)

3. **Install VSCode:**  
   - Run the downloaded file.
   - Keep clicking “Next” and finish the installation.

---

### 🎨 **Step 4: Create Your First TypeScript File**

Now that we’ve installed everything, it’s time to **write and run** your first TypeScript code! 🎯

#### 📝 **Steps:**

1. **Open VSCode:**  
   Click on the **VSCode icon** to open it.

2. **Create a New Folder:**
   - Click on **File → Open Folder**.
   - Choose a place where you want to save your project. For example:  
     ```
     C:\Projects\TypeScript
     ```

3. **Create a New File:**
   - Right-click in the left sidebar and choose **New File**.
   - Name the file `hello.ts` (all TypeScript files end with `.ts`).

---

### 📝 **Step 5: Write Your First TypeScript Code**

Let's write a simple **"Hello, World!"** program in TypeScript!

```typescript
// hello.ts
let message: string = "Hello, World!";
console.log(message);
```

#### 📚 **Explanation:**
- `let` – Creates a variable.
- `message: string` – Declares a variable named `message` that stores text (a string).
- `console.log(message)` – Displays the message on the screen.

---

### 🖥️ **Step 6: Compile TypeScript to JavaScript**

TypeScript code needs to be converted into JavaScript. We do this by using the **TypeScript Compiler**.

#### 📝 **Steps:**

1. **Open Command Prompt/Terminal:**
   - Navigate to the folder where your `hello.ts` file is saved.  
   Example:
   ```
   cd C:\Projects\TypeScript
   ```

2. **Compile TypeScript File:**
   Run the command:
   ```bash
   tsc hello.ts
   ```

3. **Check the Folder:**
   - You’ll see a new file named `hello.js` in the same folder.
   - This file is the **JavaScript version** of your TypeScript code.

---

### 🏃‍♂️ **Step 7: Run Your JavaScript Code**

We use **Node.js** to run the generated JavaScript file.

#### 📝 **Run the Code:**

1. Run the JavaScript file:
   ```bash
   node hello.js
   ```

2. You should see:
   ```
   Hello, World!
   ```

🎉 **Congratulations!** You just wrote and ran your first TypeScript code! 🚀

---

### 🧩 **Common Errors and How to Fix Them**

✅ **Error:** `tsc: command not found`  
👉 **Solution:** Make sure TypeScript is installed correctly by running:
```bash
npm install -g typescript
```

✅ **Error:** `node: command not found`  
👉 **Solution:** Check if Node.js is installed correctly by running:
```bash
node -v
```

✅ **Error:** `Cannot find module 'hello.js'`  
👉 **Solution:** Make sure you’ve compiled your TypeScript file using:
```bash
tsc hello.ts
```

---

### 🎯 **Bonus: Configure TypeScript Project with tsconfig.json**

To make your life easier, you can create a `tsconfig.json` file that stores TypeScript settings.

#### 📝 **Steps:**

1. **Create a tsconfig.json File:**
   ```bash
   tsc --init
   ```

2. This will create a `tsconfig.json` file that looks like this:
```json
{
  "compilerOptions": {
    "target": "ES6",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true
  }
}
```

3. Move your `.ts` files to the `src` folder and compile them using:
   ```bash
   tsc
   ```

4. The compiled files will be placed in the `dist` folder.

---
