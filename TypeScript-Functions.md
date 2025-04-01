## 📚 **What is a Function?**

A **function** is like a **recipe** that contains instructions to perform a specific task.  
- You give it some **ingredients** (input), and it gives you a **result** (output).  
- Functions allow you to reuse code and avoid writing the same code multiple times. 🔁  

---

### 🍳 **Example: Cooking Pancakes (Real-life Analogy)**  
- **Function Name:** `makePancakes` 🥞  
- **Ingredients (Inputs):** Flour, Eggs, Milk  
- **Instructions (Code):** Mix, Cook, and Flip  
- **Result (Output):** Delicious Pancakes! 🍯  

```typescript
function makePancakes(flour: string, eggs: number, milk: string): string {
  return `Made pancakes using ${flour}, ${eggs} eggs, and ${milk}! 🥞`;
}

console.log(makePancakes("wheat flour", 2, "almond milk"));
// Output: Made pancakes using wheat flour, 2 eggs, and almond milk! 🥞
```

---

## 📚 **1. Declaring a Function in TypeScript**

In TypeScript, a function is declared using the `function` keyword, followed by:
- **Function Name** – Name of the function.
- **Parameters** – Values passed into the function.
- **Return Type** – The type of the value that the function returns.

### 📝 **Basic Syntax:**
```typescript
function functionName(parameter1: type, parameter2: type): returnType {
  // Code goes here
  return value;
}
```

---

## 🎁 **2. Basic Example**

Let’s create a simple function that adds two numbers:

```typescript
function addNumbers(a: number, b: number): number {
  return a + b;
}

console.log(addNumbers(5, 10));  // Output: 15
```

✅ **Explanation:**
- `addNumbers` – Name of the function.
- `a` and `b` – Parameters that accept numbers.
- `number` – Return type of the function.
- `return a + b` – Returns the sum of `a` and `b`.

---

## 🎨 **3. Function with No Parameters and No Return Value**

👉 Sometimes, a function doesn’t need any inputs or return a value.

```typescript
function sayHello(): void {
  console.log("Hello, TypeScript! 🎉");
}

sayHello();  // Output: Hello, TypeScript! 🎉
```

✅ **Explanation:**
- `void` means the function **does not return** anything.

---

## 📚 **4. Function with Parameters**

👉 You can pass **parameters** to a function.

```typescript
function greet(name: string): void {
  console.log(`Hello, ${name}! 👋`);
}

greet("Lucy");  // Output: Hello, Lucy! 👋
greet("John");  // Output: Hello, John! 👋
```

---

## 🎁 **5. Function with Return Value**

👉 A function can **return a value**.

```typescript
function multiply(a: number, b: number): number {
  return a * b;
}

let result = multiply(4, 5);
console.log(result);  // Output: 20
```

✅ **Explanation:**
- `multiply` returns the product of `a` and `b`.
- `result` stores the returned value.

---

## 🔄 **6. Optional Parameters**

👉 Parameters can be **optional** by adding a `?` after the parameter name.

```typescript
function greetUser(name: string, age?: number): void {
  if (age) {
    console.log(`Hello, ${name}! You are ${age} years old.`);
  } else {
    console.log(`Hello, ${name}!`);
  }
}

greetUser("Lucy", 25);  // Output: Hello, Lucy! You are 25 years old.
greetUser("John");      // Output: Hello, John!
```

✅ **Explanation:**
- `age?` – Makes `age` optional.

---

## ⚡ **7. Default Parameters**

👉 You can provide a **default value** for a parameter.

```typescript
function greetFriend(name: string = "friend"): void {
  console.log(`Hello, ${name}! 🤗`);
}

greetFriend("Lucy");  // Output: Hello, Lucy! 🤗
greetFriend();        // Output: Hello, friend! 🤗
```

✅ **Explanation:**
- If no value is passed, `name` defaults to `"friend"`.

---

## 🧠 **8. Rest Parameters**

👉 **Rest parameters** allow you to pass **multiple values** into a function.

```typescript
function sumNumbers(...numbers: number[]): number {
  let sum = 0;
  for (let num of numbers) {
    sum += num;
  }
  return sum;
}

console.log(sumNumbers(1, 2, 3, 4, 5));  // Output: 15
```

✅ **Explanation:**
- `...numbers` gathers all arguments into an array.

---

## 🎭 **9. Arrow Functions (ES6 Syntax)**

👉 Arrow functions are a **shorter way** to write functions.

```typescript
const add = (a: number, b: number): number => {
  return a + b;
};

console.log(add(7, 3));  // Output: 10
```

✅ **Simplified Version:**
```typescript
const subtract = (a: number, b: number): number => a - b;
console.log(subtract(10, 5));  // Output: 5
```

---

## 🏗️ **10. Anonymous Functions**

👉 An **anonymous function** has no name and is stored in a variable.

```typescript
const multiplyNumbers = function (a: number, b: number): number {
  return a * b;
};

console.log(multiplyNumbers(5, 6));  // Output: 30
```

✅ **Arrow Function Equivalent:**
```typescript
const multiplyArrow = (a: number, b: number): number => a * b;
console.log(multiplyArrow(5, 6));  // Output: 30
```

---

## 🛠️ **11. Function Overloading**

👉 Function overloading allows a function to have **multiple type signatures**.

```typescript
function combine(a: string, b: string): string;
function combine(a: number, b: number): number;

function combine(a: any, b: any): any {
  return a + b;
}

console.log(combine(5, 10));       // Output: 15
console.log(combine("Hello, ", "World!"));  // Output: Hello, World!
```

✅ **Explanation:**
- The function can handle both strings and numbers.

---

## 📦 **12. Higher-Order Functions**

👉 A **higher-order function** takes another function as a parameter or returns a function.

```typescript
function doMath(operation: (a: number, b: number) => number, x: number, y: number): number {
  return operation(x, y);
}

const add = (a: number, b: number): number => a + b;
const multiply = (a: number, b: number): number => a * b;

console.log(doMath(add, 5, 3));  // Output: 8
console.log(doMath(multiply, 4, 5));  // Output: 20
```

✅ **Explanation:**
- `doMath` takes another function (`add` or `multiply`) and applies it to `x` and `y`.

---

## 🕹️ **13. Recursive Functions**

👉 A **recursive function** calls itself to solve a problem.

```typescript
function factorial(n: number): number {
  if (n === 1) {
    return 1;
  }
  return n * factorial(n - 1);
}

console.log(factorial(5));  // Output: 120
```

✅ **Explanation:**
- `factorial(5)` calls itself until `n` reaches `1`.

---
