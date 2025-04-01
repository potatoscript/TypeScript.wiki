## 🏆 **Why Learn Advanced Types?**  

TypeScript’s basic types (like `string`, `number`, and `boolean`) are great, but sometimes **real-world applications require more complex type structures**.  
Advanced types allow us to **combine, modify, and fine-tune types** for better **code safety** and **reusability**.  

---

## 🎯 **1. Intersection Types (`&`)**  

👉 **Combines multiple types into one**.  
👉 Think of it as **merging multiple objects into one**.  

### 📚 **Syntax:**  
```typescript
type TypeA = { name: string };
type TypeB = { age: number };
type Person = TypeA & TypeB; // Merging both types
```

---

### 🎁 **Example: Combining User and Employee Types**  

```typescript
type User = {
  username: string;
};

type Employee = {
  employeeId: number;
};

type Staff = User & Employee; // Merging User and Employee types

const staffMember: Staff = {
  username: "LucyBerry",
  employeeId: 12345,
};

console.log(staffMember);
```

✅ **Explanation:**  
- `Staff` is created by **merging** `User` and `Employee` types.  
- The object **must** have both `username` and `employeeId`.  

---

## 🎯 **2. Union Types (`|`)**  

👉 **A variable can be one of multiple types**.  
👉 Think of it as a **menu with multiple options** 🍽️.  

### 📚 **Syntax:**  
```typescript
type TypeA = string | number; // Can be either a string or a number
```

---

### 🎁 **Example: Function Accepting Multiple Types**  

```typescript
function display(value: string | number) {
  console.log(`Value: ${value}`);
}

display("Hello"); // ✅ Works
display(100); // ✅ Works
// display(true); ❌ ERROR: Only string or number allowed!
```

✅ **Explanation:**  
- The `display` function can accept **either a string or a number** but not other types.  

---

## 🎯 **3. Type Aliases (`type`)**  

👉 **Give a custom name to a complex type**.  
👉 Think of it as **a shortcut** ✂️.  

### 📚 **Syntax:**  
```typescript
type ID = string | number; // ID can be a string or number
```

---

### 🎁 **Example: Defining a Custom `User` Type**  

```typescript
type User = {
  id: number;
  name: string;
  isAdmin: boolean;
};

const user: User = {
  id: 1,
  name: "Lucy",
  isAdmin: true,
};
```

✅ **Explanation:**  
- Instead of writing `{ id: number, name: string, isAdmin: boolean }` every time, we use `User`.  
- This makes our code **cleaner and reusable**.  

---

## 🎯 **4. Mapped Types (`in` keyword)**  

👉 **Create new types by modifying existing ones**.  
👉 Think of it as **mass-producing similar types** 🏭.  

---

### 🎁 **Example: Making All Properties Optional**  

```typescript
type User = {
  name: string;
  age: number;
};

// Making all properties optional
type PartialUser = {
  [Key in keyof User]?: User[Key];
};

const user1: PartialUser = {
  name: "Lucy",
}; // ✅ age is optional
```

✅ **Explanation:**  
- `keyof User` gets all keys from `User` (`name` and `age`).  
- `?:` makes them **optional**.  

---

## 🎯 **5. Conditional Types (`extends ? :`)**  

👉 **Type depends on a condition**.  
👉 Think of it as **"if-else" for types**.  

---

### 🎁 **Example: Checking If Type is `string`**  

```typescript
type Check<T> = T extends string ? "Yes, it's a string" : "No, it's not a string";

type Result1 = Check<string>;  // "Yes, it's a string"
type Result2 = Check<number>;  // "No, it's not a string"
```

✅ **Explanation:**  
- If `T` is `string`, return `"Yes, it's a string"`, otherwise return `"No, it's not a string"`.  

---

## 🎯 **6. `readonly` and `Readonly<Type>`**  

👉 **Prevents modifying object properties** (makes them **immutable** 🔒).  

---

### 🎁 **Example: `readonly` Properties**  

```typescript
type User = {
  readonly id: number;
  name: string;
};

const user: User = { id: 123, name: "Lucy" };

// user.id = 456; ❌ ERROR: Cannot modify a readonly property!
```

✅ **Explanation:**  
- `id` is **readonly**, so it **cannot be changed** after assignment.  

---

### 🎁 **Example: Using `Readonly<Type>`**  

```typescript
type User = {
  id: number;
  name: string;
};

const user: Readonly<User> = { id: 123, name: "Lucy" };

// user.name = "Berry"; ❌ ERROR: Cannot modify a readonly object!
```

✅ **Explanation:**  
- `Readonly<User>` makes **all properties readonly**.  

---

## 🎯 **7. `Record<Keys, Type>`**  

👉 **Creates an object type with specific keys and values**.  
👉 Think of it as **a dictionary with fixed keys** 📖.  

---

### 🎁 **Example: Creating a Role-Based Access System**  

```typescript
type Roles = "admin" | "user" | "guest";

const permissions: Record<Roles, boolean> = {
  admin: true,
  user: false,
  guest: false,
};

console.log(permissions.admin); // ✅ Output: true
```

✅ **Explanation:**  
- `Record<Roles, boolean>` ensures `admin`, `user`, and `guest` **must be included** in the object.  

---

## 🎯 **8. Template Literal Types**  

👉 **Dynamically create string-based types**.  
👉 Think of it as **string magic** ✨.  

---

### 🎁 **Example: Combining Strings in Types**  

```typescript
type Size = "small" | "medium" | "large";
type Color = "red" | "blue" | "green";

type Product = `${Size}-${Color}`;

const tshirt: Product = "medium-blue"; // ✅ Works!
// const hat: Product = "tiny-yellow"; ❌ ERROR: Not a valid combination
```

✅ **Explanation:**  
- `Product` can only be a combination of `Size` and `Color`.  

---

## 🎯 **9. Infer (`infer`)**  

👉 **Extracts types from other types**.  
👉 Think of it as **"auto-detecting" a type**.  

---

### 🎁 **Example: Extracting Return Type**  

```typescript
type GetReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

function greet() {
  return "Hello!";
}

type GreetReturnType = GetReturnType<typeof greet>; // "string"
```

✅ **Explanation:**  
- `infer R` extracts the **return type** of a function.  

