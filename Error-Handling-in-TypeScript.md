## 📚 **What is Error Handling?**

**Error handling** is the process of detecting and managing errors during program execution.  
- Errors can occur due to **invalid input, network issues, missing files, or unexpected conditions**.  
- Without proper handling, errors can **crash the program**. 🚨

---

### 🎁 **Real-life Analogy:**

👉 **Error Handling as a Safety Net:** 🕸️  
- Imagine you’re walking on a tightrope.  
- If you slip, a **safety net** catches you and prevents you from falling.  
- Similarly, in TypeScript, error handling ensures that if something goes wrong, the program does not break.

---

## 📝 **Types of Errors in TypeScript**

1. ❗ **Syntax Errors** – Incorrect TypeScript/JavaScript syntax.  
2. ⚡ **Runtime Errors** – Errors that occur during program execution.  
3. 🚩 **Logical Errors** – Incorrect program logic that produces unexpected results.

---

## 🎯 **1. Basic Error Handling with `try...catch`**

👉 The `try...catch` block is used to handle errors **gracefully**.

### 📚 **Syntax:**

```typescript
try {
  // Code that may throw an error
} catch (error) {
  // Code to handle the error
}
```

---

### 🎁 **Example: Handling Division by Zero**

```typescript
function divide(a: number, b: number): number {
  try {
    if (b === 0) {
      throw new Error("Division by zero is not allowed!");
    }
    return a / b;
  } catch (error) {
    console.log(`Error: ${(error as Error).message}`);
    return 0;
  }
}

console.log(divide(10, 2));  // Output: 5
console.log(divide(10, 0));  // Output: Error: Division by zero is not allowed! 0
```

✅ **Explanation:**
- `throw new Error("...")` creates a new error.
- The `catch` block catches and handles the error.

---

### 🎁 **Example: Accessing Undefined Property**

```typescript
let person: any = {
  name: "Lucy",
  age: 25,
};

try {
  console.log(person.address.city); // Error: Cannot read properties of undefined
} catch (error) {
  console.log("An error occurred:", (error as Error).message);
}

// Output:
// An error occurred: Cannot read properties of undefined
```

✅ **Explanation:**
- `person.address.city` is undefined, causing a runtime error.
- The `catch` block prevents the program from crashing.

---

## 🎯 **2. Using `throw` to Generate Errors**

👉 The `throw` statement allows you to **generate your own errors**.

### 📚 **Syntax:**

```typescript
throw new Error("Error message");
```

---

### 🎁 **Example: Custom Error for Invalid Input**

```typescript
function validateAge(age: number) {
  if (age < 0) {
    throw new Error("Age cannot be negative!");
  }
  console.log(`Your age is ${age}`);
}

try {
  validateAge(-5);
} catch (error) {
  console.log(`Error: ${(error as Error).message}`);
}

// Output:
// Error: Age cannot be negative!
```

✅ **Explanation:**
- `throw new Error()` generates an error when `age < 0`.
- The `catch` block handles the error.

---

## 🎯 **3. `finally` Block**

👉 The `finally` block **always runs** after the `try...catch` block, regardless of whether an error occurs.

### 📚 **Syntax:**

```typescript
try {
  // Code that may throw an error
} catch (error) {
  // Code to handle the error
} finally {
  // Code that always runs
}
```

---

### 🎁 **Example: File Operation Simulation**

```typescript
function readFile(fileName: string) {
  try {
    if (fileName !== "data.txt") {
      throw new Error("File not found!");
    }
    console.log("File read successfully.");
  } catch (error) {
    console.log(`Error: ${(error as Error).message}`);
  } finally {
    console.log("File operation complete.");
  }
}

readFile("data.txt");
// Output:
// File read successfully.
// File operation complete.

readFile("missing.txt");
// Output:
// Error: File not found!
// File operation complete.
```

✅ **Explanation:**
- The `finally` block runs **after** the `try` and `catch` blocks.

---

## 🎯 **4. Custom Error Classes**

👉 You can create **custom error classes** to make error handling more specific.

---

### 🎁 **Example: Custom `InvalidInputError` Class**

```typescript
class InvalidInputError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "InvalidInputError";
  }
}

function processInput(input: any) {
  if (typeof input !== "string") {
    throw new InvalidInputError("Input must be a string!");
  }
  console.log(`Processing input: ${input}`);
}

try {
  processInput(123);
} catch (error) {
  if (error instanceof InvalidInputError) {
    console.log(`Custom Error: ${error.message}`);
  } else {
    console.log(`Unknown Error: ${(error as Error).message}`);
  }
}

// Output:
// Custom Error: Input must be a string!
```

✅ **Explanation:**
- `InvalidInputError` extends the built-in `Error` class.
- `processInput(123)` throws an `InvalidInputError`.

---

## 🎯 **5. Handling Multiple Errors**

👉 You can handle multiple types of errors with **specific checks** inside a `catch` block.

---

### 🎁 **Example: Multiple Error Types**

```typescript
function parseJSON(json: string) {
  try {
    let data = JSON.parse(json);
    console.log("Parsed data:", data);
  } catch (error) {
    if (error instanceof SyntaxError) {
      console.log("Invalid JSON format.");
    } else {
      console.log("Unknown error occurred.");
    }
  }
}

parseJSON('{"name": "Lucy", "age": 25}');
// Output:
// Parsed data: { name: 'Lucy', age: 25 }

parseJSON("{name: Lucy, age: 25}");
// Output:
// Invalid JSON format.
```

✅ **Explanation:**
- `JSON.parse` throws a `SyntaxError` for invalid JSON.
- Different errors can be handled using `instanceof`.

---

## 🎯 **6. Optional Error Handling with `try?` (Optional Chaining)**

👉 Optional chaining (`?.`) prevents errors when accessing deeply nested properties.

---

### 🎁 **Example: Using Optional Chaining**

```typescript
let user: any = {
  name: "Lucy",
  profile: {
    age: 25,
  },
};

console.log(user.profile?.city?.name || "City not found.");

// Output:
// City not found.
```

✅ **Explanation:**
- `?.` ensures that `profile.city.name` is accessed **safely** without causing an error.

---

## 🎯 **7. Error Handling in Asynchronous Code**

👉 You can handle errors in asynchronous operations using `try...catch` with `async/await`.

---

### 🎁 **Example: Handling API Errors**

```typescript
async function fetchData(url: string) {
  try {
    let response = await fetch(url);
    if (!response.ok) {
      throw new Error(`HTTP Error! Status: ${response.status}`);
    }
    let data = await response.json();
    console.log("Data fetched:", data);
  } catch (error) {
    console.log(`Error: ${(error as Error).message}`);
  }
}

fetchData("https://api.example.com/data");
```

✅ **Explanation:**
- `await fetch(url)` tries to fetch data from the API.
- If the response is not `ok`, an error is thrown.

---

## 🎯 **8. Catching Errors with `.catch()` in Promises**

👉 Promises can handle errors using `.catch()`.

---

### 🎁 **Example: Promise Error Handling**

```typescript
function fetchData(): Promise<string> {
  return new Promise((resolve, reject) => {
    let success = false;
    if (success) {
      resolve("Data fetched successfully!");
    } else {
      reject("Failed to fetch data.");
    }
  });
}

fetchData()
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(`Error: ${error}`);
  });

// Output:
// Error: Failed to fetch data.
```

✅ **Explanation:**
- `resolve()` triggers the success block.
- `reject()` sends the error to the `.catch()` block.

---
