## 📚 **What is a Loop?**

A **loop** is used to **repeat a block of code** multiple times until a specified condition is met.  
- Loops allow us to **iterate** through arrays, perform repetitive tasks, and avoid writing the same code multiple times.

---

### 🎁 **Real-life Analogy:**

👉 **Loop as a Playlist:** 🎧  
- Imagine you’re listening to a playlist of songs.  
- After finishing one song, the next one plays automatically until you reach the end.  
- Similarly, a loop repeats a set of instructions until the condition is satisfied.

---

## 📝 **Types of Loops in TypeScript**

1. 🔄 **for Loop**  
2. 🔄 **while Loop**  
3. 🔄 **do...while Loop**  
4. 🔄 **for...of Loop**  
5. 🔄 **for...in Loop**

---

## 🎯 **1. `for` Loop**

👉 The `for` loop repeats a block of code a fixed number of times.

### 📚 **Syntax:**

```typescript
for (initialization; condition; increment/decrement) {
  // Code to be executed
}
```

---

### 🎁 **Example: Counting from 1 to 5**

```typescript
for (let i = 1; i <= 5; i++) {
  console.log(`Count: ${i}`);
}

// Output:
// Count: 1
// Count: 2
// Count: 3
// Count: 4
// Count: 5
```

✅ **Explanation:**
- `let i = 1` → Initializes `i` to `1`.
- `i <= 5` → Loop continues while `i` is less than or equal to `5`.
- `i++` → Increments `i` by `1` after each iteration.

---

### 🎁 **Example: Printing Array Elements**

```typescript
let fruits: string[] = ["Apple", "Banana", "Cherry"];

for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}

// Output:
// Apple
// Banana
// Cherry
```

✅ **Explanation:**
- `i < fruits.length` ensures the loop runs until the end of the array.

---

## 🎯 **2. `while` Loop**

👉 The `while` loop executes a block of code **as long as** the condition is `true`.

### 📚 **Syntax:**

```typescript
while (condition) {
  // Code to be executed
}
```

---

### 🎁 **Example: Counting Down from 5**

```typescript
let count: number = 5;

while (count > 0) {
  console.log(`Countdown: ${count}`);
  count--;
}

// Output:
// Countdown: 5
// Countdown: 4
// Countdown: 3
// Countdown: 2
// Countdown: 1
```

✅ **Explanation:**
- `count > 0` → Loop continues while `count` is greater than `0`.
- `count--` → Decreases `count` by `1` after each iteration.

---

### 🎁 **Example: Printing Even Numbers**

```typescript
let num: number = 2;

while (num <= 10) {
  console.log(num);
  num += 2;
}

// Output:
// 2
// 4
// 6
// 8
// 10
```

✅ **Explanation:**
- The loop prints even numbers by incrementing `num` by `2` each time.

---

## 🎯 **3. `do...while` Loop**

👉 The `do...while` loop is similar to `while`, but it executes the code **at least once**, even if the condition is `false`.

### 📚 **Syntax:**

```typescript
do {
  // Code to be executed
} while (condition);
```

---

### 🎁 **Example: Counting to 3**

```typescript
let num: number = 1;

do {
  console.log(`Number: ${num}`);
  num++;
} while (num <= 3);

// Output:
// Number: 1
// Number: 2
// Number: 3
```

✅ **Explanation:**
- The block is executed **before** checking the condition.
- `num <= 3` is checked **after** the first iteration.

---

### 🎁 **Example: Executing Once Even if Condition is False**

```typescript
let x: number = 5;

do {
  console.log(`Value of x: ${x}`);
  x++;
} while (x < 5);

// Output:
// Value of x: 5
```

✅ **Explanation:**
- Even though `x < 5` is `false`, the block is executed once.

---

## 🎯 **4. `for...of` Loop**

👉 The `for...of` loop iterates over the **values** in an array, string, or iterable object.

### 📚 **Syntax:**

```typescript
for (let element of iterable) {
  // Code to be executed
}
```

---

### 🎁 **Example: Printing Array Elements**

```typescript
let colors: string[] = ["Red", "Green", "Blue"];

for (let color of colors) {
  console.log(color);
}

// Output:
// Red
// Green
// Blue
```

✅ **Explanation:**
- `color` takes the value of each element from `colors` in each iteration.

---

### 🎁 **Example: Looping Through a String**

```typescript
let word: string = "HELLO";

for (let letter of word) {
  console.log(letter);
}

// Output:
// H
// E
// L
// L
// O
```

✅ **Explanation:**
- `letter` takes one character from `word` in each iteration.

---

## 🎯 **5. `for...in` Loop**

👉 The `for...in` loop iterates over the **keys/indexes** of an object or array.

### 📚 **Syntax:**

```typescript
for (let key in object) {
  // Code to be executed
}
```

---

### 🎁 **Example: Looping Through Object Properties**

```typescript
let person = {
  name: "Lucy",
  age: 25,
  city: "Tokyo"
};

for (let key in person) {
  console.log(`${key}: ${person[key]}`);
}

// Output:
// name: Lucy
// age: 25
// city: Tokyo
```

✅ **Explanation:**
- `key` takes each property name (key) of `person`.
- `person[key]` accesses the value of each property.

---

### 🎁 **Example: Looping Through Array Indexes**

```typescript
let fruits: string[] = ["Apple", "Banana", "Cherry"];

for (let index in fruits) {
  console.log(`Index: ${index}, Value: ${fruits[index]}`);
}

// Output:
// Index: 0, Value: Apple
// Index: 1, Value: Banana
// Index: 2, Value: Cherry
```

✅ **Explanation:**
- `index` takes the index of each element in `fruits`.

---

## 🎨 **6. Loop Control Statements**

### ❌ **(a) `break` – Exit a Loop Early**

```typescript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    break;
  }
  console.log(i);
}

// Output:
// 1
// 2
```

✅ **Explanation:**
- `break` terminates the loop when `i === 3`.

---

### 🔄 **(b) `continue` – Skip an Iteration**

```typescript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    continue;
  }
  console.log(i);
}

// Output:
// 1
// 2
// 4
// 5
```

✅ **Explanation:**
- `continue` skips the iteration when `i === 3` and continues with the next iteration.

---

## 🧩 **7. Nested Loops**

👉 You can place one loop inside another loop.

```typescript
for (let i = 1; i <= 3; i++) {
  for (let j = 1; j <= 2; j++) {
    console.log(`i: ${i}, j: ${j}`);
  }
}

// Output:
// i: 1, j: 1
// i: 1, j: 2
// i: 2, j: 1
// i: 2, j: 2
// i: 3, j: 1
// i: 3, j: 2
```

✅ **Explanation:**
- The **outer loop** runs 3 times.
- The **inner loop** runs 2 times for each outer loop iteration.

---

## 🧠 **8. Looping Through Arrays with Different Loops**

### ✅ **Using `for` Loop**

```typescript
let fruits: string[] = ["Apple", "Banana", "Cherry"];

for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
```

---

### ✅ **Using `for...of` Loop**

```typescript
for (let fruit of fruits) {
  console.log(fruit);
}
```

---

### ✅ **Using `forEach()`**

```typescript
fruits.forEach((fruit) => {
  console.log(fruit);
});
```

