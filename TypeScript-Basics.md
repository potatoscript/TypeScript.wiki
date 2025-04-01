### 🧑‍💻 **What is TypeScript?**

TypeScript is like **JavaScript with superpowers!** 💥 It adds extra features that help us write **better, faster, and error-free** code. TypeScript **checks your code** and lets you know if something is wrong before running it. This makes it easier to fix mistakes and build amazing apps! 🌟

---

## 📚 **Table of Contents:**
1. [🔢 Variables and Data Types](#-variables-and-data-types)
2. [🔄 Operators](#-operators)
3. [📚 Comments](#-comments)
4. [🔁 Loops](#-loops)
5. [🔀 Conditional Statements](#-conditional-statements)
6. [🔧 Functions](#-functions)
7. [🗂️ Arrays](#-arrays)
8. [📦 Objects](#-objects)
9. [🎁 Enums](#-enums)
10. [🏁 Summary](#-summary)

---

## 🔢 **1. Variables and Data Types**

👉 A **variable** is like a **box** where you can store things, such as numbers, text, or true/false values.

### 🎁 **Declaring a Variable**
In TypeScript, we use `let` or `const` to create variables.

```typescript
let age: number = 10;    // Number (整数)
let name: string = "Lucy"; // String (文字列)
let isHappy: boolean = true;  // Boolean (真偽値)
```

### 📚 **Data Types in TypeScript:**

| Type       | Description                   | Example                  |
|------------|------------------------------|--------------------------|
| `number`   | Numbers (integers, decimals)   | `let age: number = 12;` |
| `string`   | Text or characters             | `let name: string = "John";` |
| `boolean`  | True or false                  | `let isHappy: boolean = true;` |
| `any`      | Any type of value              | `let data: any = 25;` |
| `undefined` | No value assigned yet          | `let result: undefined;` |
| `null`     | Empty or no value              | `let empty: null = null;` |

---

## 🔄 **2. Operators**

👉 **Operators** perform operations like adding, subtracting, and comparing values.

### ✨ **Arithmetic Operators**

| Operator | Description      | Example      |
|----------|------------------|--------------|
| `+`      | Addition          | `5 + 3 → 8`  |
| `-`      | Subtraction       | `9 - 4 → 5`  |
| `*`      | Multiplication    | `6 * 2 → 12` |
| `/`      | Division          | `8 / 2 → 4`  |
| `%`      | Modulus (remainder) | `7 % 3 → 1` |

### 🎯 **Example:**
```typescript
let x: number = 10;
let y: number = 5;

console.log(x + y); // 15
console.log(x - y); // 5
console.log(x * y); // 50
console.log(x / y); // 2
console.log(x % y); // 0
```

---

## 📚 **3. Comments**

👉 **Comments** are used to explain code. They are ignored by the computer but help humans understand the code.

- **Single-line comment:**
```typescript
// This is a comment
let name: string = "Lucy"; // Another comment
```

- **Multi-line comment:**
```typescript
/*
This is a
multi-line comment
*/
let age: number = 25;
```

---

## 🔁 **4. Loops**

👉 **Loops** help us repeat actions **multiple times**.

### 🔄 **For Loop**
```typescript
for (let i = 1; i <= 5; i++) {
  console.log("Number: " + i);
}
```
👆 This prints numbers from **1 to 5**.

### 🔄 **While Loop**
```typescript
let count: number = 1;

while (count <= 3) {
  console.log("Count: " + count);
  count++;
}
```
👆 This prints **Count: 1, 2, 3**.

---

## 🔀 **5. Conditional Statements**

👉 **Conditional statements** allow us to make decisions in our code.

### ✅ **If Statement**
```typescript
let age: number = 18;

if (age >= 18) {
  console.log("You are an adult!");
} else {
  console.log("You are a child.");
}
```

### 🔄 **Switch Statement**
```typescript
let day: string = "Monday";

switch (day) {
  case "Monday":
    console.log("Start of the week!");
    break;
  case "Friday":
    console.log("Weekend is near!");
    break;
  default:
    console.log("It's just another day.");
}
```

---

## 🔧 **6. Functions**

👉 **Functions** are blocks of code that perform a task when called.

### 🎁 **Defining a Function**
```typescript
function greet(name: string): void {
  console.log("Hello, " + name + "!");
}

greet("Lucy");  // Outputs: Hello, Lucy!
```

### 📝 **Return Values**
```typescript
function add(x: number, y: number): number {
  return x + y;
}

console.log(add(5, 3));  // Outputs: 8
```

---

## 🗂️ **7. Arrays**

👉 An **array** stores multiple values in a single variable.

### 📚 **Declaring an Array**
```typescript
let fruits: string[] = ["Apple", "Banana", "Cherry"];
console.log(fruits[0]);  // Outputs: Apple
```

### 🔄 **Looping Through an Array**
```typescript
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
```

---

## 📦 **8. Objects**

👉 An **object** groups related information together.

### 🎁 **Defining an Object**
```typescript
let person = {
  name: "Lucy",
  age: 25,
  isHappy: true
};

console.log(person.name);  // Outputs: Lucy
```

---

## 🎁 **9. Enums**

👉 **Enums** define a set of named values.

### 📚 **Example:**
```typescript
enum Direction {
  Up,
  Down,
  Left,
  Right
}

let move: Direction = Direction.Up;
console.log(move);  // Outputs: 0
```

