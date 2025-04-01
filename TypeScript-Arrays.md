## 📚 **What is an Array?**

An **array** is a collection of **elements** stored in a single variable.  
- Arrays allow you to store **multiple values** of the same type in one place.
- In TypeScript, you can specify the **type** of elements that an array can hold.

---

### 🎁 **Real-life Analogy:**

👉 **Array as a Bookshelf:** 📚  
- Imagine a bookshelf that holds books.  
- Each slot contains one book, and all books are of the same type (e.g., all comic books or all novels).  
- Similarly, an array holds multiple values of the **same type**.

---

## 📝 **Basic Syntax of an Array in TypeScript**

```typescript
let arrayName: type[] = [element1, element2, element3];
```

✅ **Explanation:**
- `arrayName` is the name of the array.
- `type[]` indicates the type of the elements.
- Elements are stored inside `[]` (square brackets).

---

## 🎁 **1. Creating a Basic Array**

Let’s create an array of numbers:

```typescript
let numbers: number[] = [10, 20, 30, 40, 50];
console.log(numbers);  // Output: [10, 20, 30, 40, 50]
```

✅ **Explanation:**
- `numbers` is an array of `number` type.
- The array contains 5 elements.

---

## 📚 **2. Creating an Array with Strings**

```typescript
let fruits: string[] = ["Apple", "Banana", "Cherry"];
console.log(fruits);  // Output: ["Apple", "Banana", "Cherry"]
```

✅ **Explanation:**
- `fruits` is an array of `string` type.
- It contains the names of fruits.

---

## 🔢 **3. Array of Boolean Values**

```typescript
let statusFlags: boolean[] = [true, false, true];
console.log(statusFlags);  // Output: [true, false, true]
```

✅ **Explanation:**
- `statusFlags` is an array of `boolean` type.

---

## 🎨 **4. Accessing Elements in an Array**

👉 Array elements are accessed using **index numbers**, starting from `0`.

```typescript
let colors: string[] = ["Red", "Green", "Blue"];
console.log(colors[0]);  // Output: Red
console.log(colors[1]);  // Output: Green
console.log(colors[2]);  // Output: Blue
```

✅ **Explanation:**
- `colors[0]` gives the first element (`Red`).
- `colors[1]` gives the second element (`Green`).
- `colors[2]` gives the third element (`Blue`).

---

## 🎯 **5. Modifying Array Elements**

```typescript
let scores: number[] = [90, 85, 88];
scores[1] = 95;  // Modifying second element
console.log(scores);  // Output: [90, 95, 88]
```

✅ **Explanation:**
- `scores[1]` changes the value at index `1` from `85` to `95`.

---

## 🔍 **6. Finding Array Length**

👉 Use `.length` to get the number of elements in an array.

```typescript
let animals: string[] = ["Dog", "Cat", "Bird"];
console.log(animals.length);  // Output: 3
```

✅ **Explanation:**
- `animals.length` returns `3` because the array has 3 elements.

---

## 🧠 **7. Adding Elements to an Array**

### 📥 **(a) Using `push()`**

👉 Adds elements to the **end** of the array.

```typescript
let cities: string[] = ["Tokyo", "Paris"];
cities.push("New York");
console.log(cities);  // Output: ["Tokyo", "Paris", "New York"]
```

---

### 📥 **(b) Using `unshift()`**

👉 Adds elements to the **beginning** of the array.

```typescript
let languages: string[] = ["Japanese", "French"];
languages.unshift("English");
console.log(languages);  // Output: ["English", "Japanese", "French"]
```

---

## 🗑️ **8. Removing Elements from an Array**

### 📤 **(a) Using `pop()`**

👉 Removes the **last** element.

```typescript
let cars: string[] = ["Honda", "Toyota", "BMW"];
cars.pop();
console.log(cars);  // Output: ["Honda", "Toyota"]
```

---

### 📤 **(b) Using `shift()`**

👉 Removes the **first** element.

```typescript
let flowers: string[] = ["Rose", "Lily", "Tulip"];
flowers.shift();
console.log(flowers);  // Output: ["Lily", "Tulip"]
```

---

## 🔀 **9. Array Methods**

### 📚 **(a) `concat()` – Merging Arrays**

```typescript
let arr1: number[] = [1, 2, 3];
let arr2: number[] = [4, 5, 6];

let mergedArray = arr1.concat(arr2);
console.log(mergedArray);  // Output: [1, 2, 3, 4, 5, 6]
```

---

### 🔄 **(b) `reverse()` – Reversing an Array**

```typescript
let letters: string[] = ["A", "B", "C"];
letters.reverse();
console.log(letters);  // Output: ["C", "B", "A"]
```

---

### 📐 **(c) `sort()` – Sorting an Array**

```typescript
let numbers: number[] = [5, 3, 8, 1];
numbers.sort();
console.log(numbers);  // Output: [1, 3, 5, 8]
```

---

### 🧹 **(d) `splice()` – Adding/Removing Elements**

```typescript
let fruits: string[] = ["Apple", "Banana", "Cherry"];

// Adding elements
fruits.splice(1, 0, "Orange", "Pineapple");
console.log(fruits);  // Output: ["Apple", "Orange", "Pineapple", "Banana", "Cherry"]

// Removing elements
fruits.splice(2, 1);
console.log(fruits);  // Output: ["Apple", "Orange", "Banana", "Cherry"]
```

---

### 🔍 **(e) `slice()` – Copying Part of an Array**

```typescript
let colors: string[] = ["Red", "Green", "Blue", "Yellow"];
let slicedColors = colors.slice(1, 3);
console.log(slicedColors);  // Output: ["Green", "Blue"]
```

---

## 📚 **10. Looping Through an Array**

### 🔄 **(a) Using `for` Loop**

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

---

### 🔄 **(b) Using `for...of` Loop**

```typescript
for (let fruit of fruits) {
  console.log(fruit);
}
// Output:
// Apple
// Banana
// Cherry
```

---

### 🔄 **(c) Using `forEach()` Method**

```typescript
fruits.forEach((fruit) => {
  console.log(fruit);
});
// Output:
// Apple
// Banana
// Cherry
```

---

## 🏗️ **11. Multidimensional Arrays**

👉 Arrays can contain other arrays, forming **multidimensional arrays**.

```typescript
let matrix: number[][] = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

console.log(matrix[0][1]);  // Output: 2
console.log(matrix[2][2]);  // Output: 9
```

✅ **Explanation:**
- `matrix[0][1]` accesses the second element (`2`) from the first row.
- `matrix[2][2]` accesses the last element (`9`) from the last row.

---

## 🧠 **12. Tuple – Fixed Length Array**

👉 A **tuple** is an array with a fixed number of elements and specific types.

```typescript
let person: [string, number] = ["Lucy", 25];
console.log(person[0]);  // Output: Lucy
console.log(person[1]);  // Output: 25
```

✅ **Explanation:**
- `person` has two elements: a `string` and a `number`.

---

## 🚀 **13. Destructuring Arrays**

👉 Destructuring allows you to extract values from an array and assign them to variables.

```typescript
let fruits: string[] = ["Apple", "Banana", "Cherry"];
let [first, second, third] = fruits;

console.log(first);  // Output: Apple
console.log(second); // Output: Banana
console.log(third);  // Output: Cherry
```

---

## 🕹️ **14. Spread Operator with Arrays**

👉 The **spread operator (`...`)** expands the elements of an array.

```typescript
let numbers: number[] = [1, 2, 3];
let newNumbers: number[] = [...numbers, 4, 5];
console.log(newNumbers);  // Output: [1, 2, 3, 4, 5]
```

✅ **Explanation:**
- `...numbers` spreads the existing array into individual elements.

