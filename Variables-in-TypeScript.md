## 📚 **What is a Variable?**

A **variable** is like a **box** where we can **store information**.  
For example:
- You can store **your age** in a variable called `age`.
- You can store **your name** in a variable called `name`.
- You can store **true or false** in a variable called `isHappy`.

---

### 📦 **Declaring a Variable in TypeScript**

In TypeScript, we use three keywords to create (declare) a variable:
- `let` – Used when the value can change.
- `const` – Used when the value **cannot** change.
- `var` – Similar to `let`, but not recommended for modern TypeScript.

---

## 📚 **1. Using `let`**

👉 **`let` is used when the value can change later.**  
You can **change** the value of the variable after declaring it.

```typescript
let age: number = 10;
console.log(age);  // Output: 10

age = 12;  // Changing the value
console.log(age);  // Output: 12
```

✅ **Why use `let`?**
- You can change the value whenever you need.
- Useful when the value might be updated in the future.

---

## 🔐 **2. Using `const`**

👉 **`const` is used when the value should not change.**  
Once a value is assigned to a `const` variable, it **cannot be changed**.

```typescript
const name: string = "Lucy";
console.log(name);  // Output: Lucy

// Trying to change the value will cause an error
// name = "John";  // ❌ Error: Assignment to constant variable.
```

✅ **Why use `const`?**
- It prevents accidental changes to the value.
- It’s safer and makes the code more predictable.

---

## ⚠️ **3. Using `var` (Old Way)**

👉 **`var` was used in older JavaScript versions.**  
It behaves similarly to `let`, but it has some issues with **block scope** (which we’ll discuss later).  
In TypeScript, it's better to use `let` and `const` instead of `var`.

```typescript
var city: string = "Tokyo";
console.log(city);  // Output: Tokyo

city = "Osaka";
console.log(city);  // Output: Osaka
```

---

## 🎁 **4. Variable Naming Rules**

When creating variables, follow these rules:
✅ Variable names **cannot** start with a number.  
✅ Variable names **cannot** use spaces.  
✅ Variable names **can** use letters, numbers, underscores, and dollar signs.  

```typescript
let myName: string = "Lucy";  // ✅ Correct
let my_name: string = "Berry";  // ✅ Correct
let $price: number = 10;  // ✅ Correct
let 1stUser: string = "John";  // ❌ Error
let user name: string = "Anna";  // ❌ Error
```

---

## 📚 **5. Data Types in TypeScript**

TypeScript is **smart** and allows us to specify the **type of data** a variable can hold.  
This is called **type annotation**.

| Type       | Description                    | Example                  |
|------------|-------------------------------|--------------------------|
| `number`   | Numbers (integers, decimals)   | `let age: number = 12;`  |
| `string`   | Text or characters              | `let name: string = "John";` |
| `boolean`  | True or false                   | `let isHappy: boolean = true;` |
| `any`      | Any type of value               | `let data: any = 25;`    |
| `undefined` | No value assigned yet          | `let result: undefined;` |
| `null`     | Empty or no value               | `let empty: null = null;` |

---

## 📚 **6. Examples of Variables with Different Types**

### 🔢 **Number**
```typescript
let age: number = 25;
let height: number = 5.9;
console.log(age, height);  // Output: 25, 5.9
```

---

### 🔡 **String**
```typescript
let firstName: string = "Lucy";
let message: string = "Welcome to TypeScript!";
console.log(firstName, message);  // Output: Lucy, Welcome to TypeScript!
```

---

### ✅ **Boolean**
```typescript
let isHappy: boolean = true;
let isLoggedIn: boolean = false;
console.log(isHappy, isLoggedIn);  // Output: true, false
```

---

### 🎁 **Any Type**
```typescript
let data: any = "Hello";  // Can be a string
console.log(data);  // Output: Hello

data = 42;  // Now it’s a number
console.log(data);  // Output: 42
```

---

### 📝 **Undefined and Null**
```typescript
let notAssigned: undefined;
let emptyValue: null = null;
console.log(notAssigned, emptyValue);  // Output: undefined, null
```

---

## 🧠 **7. Type Inference**

👉 TypeScript is smart and can **guess the type** of a variable.  
If you don’t specify a type, TypeScript **automatically assigns one**.

```typescript
let company = "Microsoft";  // TypeScript infers 'string'
console.log(company);  // Output: Microsoft

let price = 100;  // TypeScript infers 'number'
console.log(price);  // Output: 100
```

✅ **Pro Tip:** Even though TypeScript can guess the type, it's always better to specify the type explicitly for better code quality.

---

## 📚 **8. Template Strings (String Interpolation)**

👉 Template strings allow you to combine variables and text easily using **backticks (`)**.

```typescript
let name: string = "Lucy";
let age: number = 25;

let message: string = `Hello, my name is ${name} and I am ${age} years old.`;
console.log(message);
```

---

## 🖥️ **9. Constants vs. Variables**

Here’s a quick comparison between `let` and `const`:

| Feature       | `let`                   | `const`                 |
|---------------|-------------------------|-------------------------|
| Can reassign? | ✅ Yes                   | ❌ No                   |
| Can change type? | ❌ No                   | ❌ No                   |
| Scope         | Block-scoped             | Block-scoped            |
| Usage         | When value may change    | When value should not change |

---

## 🔥 **10. Block Scope and Global Scope**

👉 **Scope** determines where a variable can be accessed.

### 🎯 **Block Scope (`let` and `const`)**
```typescript
{
  let x = 10;
  console.log(x);  // ✅ Accessible inside the block
}
// console.log(x);  // ❌ Error: x is not defined
```

### 🌐 **Global Scope (`var`)**
```typescript
var y = 20;
{
  var y = 30;
}
console.log(y);  // ✅ Accessible everywhere, Output: 30
```

