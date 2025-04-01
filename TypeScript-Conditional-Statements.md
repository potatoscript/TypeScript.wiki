## 📚 **What is a Conditional Statement?**

A **conditional statement** lets you decide which block of code to execute **based on certain conditions**.  
- It checks whether a condition is `true` or `false` and then runs different blocks of code.

---

### 🎁 **Real-life Analogy:**

👉 **Conditional as Traffic Lights:** 🚦  
- **Red Light:** Stop if the light is red.  
- **Green Light:** Move if the light is green.  
- **Yellow Light:** Slow down if the light is yellow.  
Similarly, in TypeScript, different actions are performed depending on the condition.

---

## 📝 **Types of Conditional Statements in TypeScript**

1. ✅ **if Statement**  
2. ✅ **if...else Statement**  
3. ✅ **if...else if...else Statement**  
4. ✅ **switch Statement**  
5. ✅ **Ternary Operator (`? :`)**

---

## 🎯 **1. `if` Statement**

👉 The `if` statement executes a block of code **only if** the condition is `true`.

### 📚 **Syntax:**

```typescript
if (condition) {
  // Code to execute if condition is true
}
```

---

### 🎁 **Example: Checking Age for Driving**

```typescript
let age: number = 18;

if (age >= 18) {
  console.log("You are allowed to drive.");
}

// Output:
// You are allowed to drive.
```

✅ **Explanation:**
- `age >= 18` is `true`, so the message is printed.

---

### 🎁 **Example: Checking Temperature**

```typescript
let temperature: number = 30;

if (temperature > 25) {
  console.log("It's hot outside! ☀️");
}

// Output:
// It's hot outside! ☀️
```

✅ **Explanation:**
- `temperature > 25` is `true`, so the code inside the `if` block runs.

---

## 🎯 **2. `if...else` Statement**

👉 The `if...else` statement runs one block of code **if the condition is true**, and another block **if the condition is false**.

### 📚 **Syntax:**

```typescript
if (condition) {
  // Code if condition is true
} else {
  // Code if condition is false
}
```

---

### 🎁 **Example: Checking Voting Eligibility**

```typescript
let age: number = 16;

if (age >= 18) {
  console.log("You can vote.");
} else {
  console.log("You cannot vote yet.");
}

// Output:
// You cannot vote yet.
```

✅ **Explanation:**
- `age >= 18` is `false`, so the code inside the `else` block runs.

---

### 🎁 **Example: Comparing Two Numbers**

```typescript
let x: number = 5;
let y: number = 8;

if (x > y) {
  console.log("x is greater than y.");
} else {
  console.log("x is less than or equal to y.");
}

// Output:
// x is less than or equal to y.
```

✅ **Explanation:**
- `x > y` is `false`, so the `else` block executes.

---

## 🎯 **3. `if...else if...else` Statement**

👉 The `if...else if...else` statement checks **multiple conditions**.

### 📚 **Syntax:**

```typescript
if (condition1) {
  // Code if condition1 is true
} else if (condition2) {
  // Code if condition2 is true
} else {
  // Code if none of the conditions are true
}
```

---

### 🎁 **Example: Grading System**

```typescript
let score: number = 85;

if (score >= 90) {
  console.log("Grade: A");
} else if (score >= 80) {
  console.log("Grade: B");
} else if (score >= 70) {
  console.log("Grade: C");
} else {
  console.log("Grade: F");
}

// Output:
// Grade: B
```

✅ **Explanation:**
- `score >= 90` is `false`,  
- `score >= 80` is `true`, so `Grade: B` is printed.

---

### 🎁 **Example: Weather Conditions**

```typescript
let weather: string = "rainy";

if (weather === "sunny") {
  console.log("It's a bright day! ☀️");
} else if (weather === "rainy") {
  console.log("It's raining! ☔");
} else if (weather === "cloudy") {
  console.log("It's cloudy today. ☁️");
} else {
  console.log("Weather is unpredictable. 🌪️");
}

// Output:
// It's raining! ☔
```

✅ **Explanation:**
- `weather === "rainy"` is `true`, so the `rainy` message is displayed.

---

## 🎯 **4. `switch` Statement**

👉 The `switch` statement tests **multiple values** and runs the block where the value matches.

### 📚 **Syntax:**

```typescript
switch (expression) {
  case value1:
    // Code if expression equals value1
    break;
  case value2:
    // Code if expression equals value2
    break;
  default:
    // Code if no match is found
}
```

---

### 🎁 **Example: Choosing a Fruit**

```typescript
let fruit: string = "Apple";

switch (fruit) {
  case "Apple":
    console.log("You chose an apple. 🍎");
    break;
  case "Banana":
    console.log("You chose a banana. 🍌");
    break;
  case "Cherry":
    console.log("You chose a cherry. 🍒");
    break;
  default:
    console.log("Unknown fruit. 🥭");
}

// Output:
// You chose an apple. 🍎
```

✅ **Explanation:**
- `fruit` matches `Apple`, so the `Apple` case runs.

---

### 🎁 **Example: Days of the Week**

```typescript
let day: number = 3;

switch (day) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  case 3:
    console.log("Wednesday");
    break;
  case 4:
    console.log("Thursday");
    break;
  case 5:
    console.log("Friday");
    break;
  default:
    console.log("Weekend! 🎉");
}

// Output:
// Wednesday
```

✅ **Explanation:**
- `day` equals `3`, so it prints `Wednesday`.

---

## 🎯 **5. Ternary Operator (`? :`)**

👉 The ternary operator is a **shorthand for if...else** statements.  
- It evaluates a condition and returns **one of two values** based on whether the condition is `true` or `false`.

### 📚 **Syntax:**

```typescript
condition ? value_if_true : value_if_false;
```

---

### 🎁 **Example: Checking Even or Odd Number**

```typescript
let number: number = 10;

let result = number % 2 === 0 ? "Even" : "Odd";
console.log(result);

// Output:
// Even
```

✅ **Explanation:**
- `number % 2 === 0` is `true`, so `"Even"` is assigned to `result`.

---

### 🎁 **Example: Checking Voting Eligibility**

```typescript
let age: number = 17;

let canVote = age >= 18 ? "You can vote." : "You cannot vote yet.";
console.log(canVote);

// Output:
// You cannot vote yet.
```

✅ **Explanation:**
- Since `age >= 18` is `false`, the second option (`"You cannot vote yet."`) is returned.

---

## 📚 **6. Nested Conditional Statements**

👉 You can place one conditional statement inside another.

---

### 🎁 **Example: Nested `if...else` Statement**

```typescript
let num: number = 10;

if (num > 0) {
  if (num % 2 === 0) {
    console.log("Positive Even Number.");
  } else {
    console.log("Positive Odd Number.");
  }
} else {
  console.log("Negative Number or Zero.");
}

// Output:
// Positive Even Number.
```

✅ **Explanation:**
- The first condition (`num > 0`) is `true`.
- The inner condition (`num % 2 === 0`) is also `true`.

---

## 🧠 **7. Comparing Different Conditions**

| Condition Type  | Example                          | Description                        |
|----------------|-----------------------------------|------------------------------------|
| Equality (`==`) | `5 == "5"` → `true`               | Compares values, ignores types     |
| Strict Equality (`===`) | `5 === "5"` → `false`  | Compares values and types          |
| Not Equal (`!=`) | `10 != 5` → `true`               | Checks if values are not equal     |
| Greater Than (`>`) | `10 > 5` → `true`              | Checks if left is greater          |
| Less Than (`<`) | `5 < 10` → `true`                | Checks if left is smaller          |
| Greater or Equal (`>=`) | `5 >= 5` → `true`        | Checks if left is greater or equal |
| Less or Equal (`<=`) | `4 <= 5` → `true`           | Checks if left is less or equal    |

