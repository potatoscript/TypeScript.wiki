## 📚 **What is a Class?**

A **class** is like a **blueprint** used to create objects.  
- Think of a class as a **template** that defines the **properties** (characteristics) and **methods** (actions) of an object.
- You can use this blueprint to create multiple objects with similar characteristics.

---

### 🎁 **Real-life Analogy:**

👉 Imagine a **blueprint for a car**. 🚗  
- **Properties:** Color, Brand, Model  
- **Methods:** Start(), Drive(), Brake()  

You can create **many cars** from the same blueprint but with different colors, brands, and models! 🎉  

---

## 📝 **Basic Syntax of a Class in TypeScript**

```typescript
class ClassName {
  // Properties
  propertyName: type;

  // Constructor (to initialize properties)
  constructor(parameterName: type) {
    this.propertyName = parameterName;
  }

  // Methods
  methodName(): returnType {
    // Code here
  }
}
```

---

## 🎁 **1. Creating a Basic Class**

Let’s create a simple class called `Car`:

```typescript
class Car {
  // Property
  brand: string;

  // Constructor to initialize the brand
  constructor(brand: string) {
    this.brand = brand;
  }

  // Method to display brand
  displayBrand(): void {
    console.log(`This car is a ${this.brand}. 🚗`);
  }
}

// Creating an object of the Car class
let myCar = new Car("Toyota");
myCar.displayBrand();  // Output: This car is a Toyota. 🚗
```

✅ **Explanation:**
- `Car` is the class name.
- `brand` is a property that stores the brand name.
- `constructor` initializes the `brand` property.
- `displayBrand()` is a method that prints the brand of the car.

---

## 🧠 **2. Creating Multiple Objects from a Class**

```typescript
let car1 = new Car("Honda");
let car2 = new Car("Tesla");

car1.displayBrand();  // Output: This car is a Honda. 🚗
car2.displayBrand();  // Output: This car is a Tesla. 🚗
```

✅ **Explanation:**
- We created multiple car objects using the `Car` class.
- Each object has its own `brand` value.

---

## 📚 **3. Adding Multiple Properties and Methods**

👉 We can add multiple **properties** and **methods** to a class.

```typescript
class Person {
  name: string;
  age: number;

  // Constructor to initialize properties
  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  // Method to greet
  greet(): void {
    console.log(`Hello, my name is ${this.name} and I am ${this.age} years old.`);
  }

  // Method to check if the person is an adult
  isAdult(): boolean {
    return this.age >= 18;
  }
}

// Creating an object of the Person class
let person1 = new Person("Lucy", 25);
person1.greet();  // Output: Hello, my name is Lucy and I am 25 years old.
console.log(person1.isAdult());  // Output: true
```

✅ **Explanation:**
- `name` and `age` are properties.
- `greet()` prints a greeting message.
- `isAdult()` checks if the person is an adult.

---

## 🔐 **4. Access Modifiers (public, private, protected)**

👉 **Access Modifiers** define how the properties and methods can be accessed.  

| Modifier    | Accessible Within Class | Accessible in Derived Class | Accessible Outside Class |
|-------------|-------------------------|----------------------------|--------------------------|
| `public`    | ✅ Yes                    | ✅ Yes                      | ✅ Yes                   |
| `private`   | ✅ Yes                    | ❌ No                       | ❌ No                    |
| `protected` | ✅ Yes                    | ✅ Yes                      | ❌ No                    |

---

### 🌐 **(a) public Modifier (Default)**

👉 `public` properties and methods can be accessed from **anywhere**.

```typescript
class Animal {
  public name: string;

  constructor(name: string) {
    this.name = name;
  }

  public makeSound(): void {
    console.log(`${this.name} makes a sound! 🐾`);
  }
}

let dog = new Animal("Dog");
dog.makeSound();  // Output: Dog makes a sound! 🐾
```

---

### 🔒 **(b) private Modifier**

👉 `private` properties and methods can only be accessed **within the class**.

```typescript
class BankAccount {
  private balance: number;

  constructor(initialBalance: number) {
    this.balance = initialBalance;
  }

  public getBalance(): number {
    return this.balance;
  }
}

let account = new BankAccount(1000);
console.log(account.getBalance());  // ✅ Output: 1000
// console.log(account.balance);  // ❌ Error: Property 'balance' is private
```

---

### 🛡️ **(c) protected Modifier**

👉 `protected` properties can be accessed **within the class and subclasses**.

```typescript
class Parent {
  protected familyName: string = "Smith";
}

class Child extends Parent {
  showFamilyName(): void {
    console.log(`Our family name is ${this.familyName}.`);
  }
}

let child = new Child();
child.showFamilyName();  // Output: Our family name is Smith.
```

---

## 📚 **5. Getters and Setters**

👉 **Getters** and **setters** allow you to control how properties are accessed and modified.

```typescript
class User {
  private _password: string;

  constructor(password: string) {
    this._password = password;
  }

  // Getter to read password
  get password(): string {
    return this._password.replace(/./g, "*");  // Hides the actual password
  }

  // Setter to update password
  set password(newPassword: string) {
    if (newPassword.length >= 6) {
      this._password = newPassword;
    } else {
      console.log("Password must be at least 6 characters long!");
    }
  }
}

let user = new User("secret123");
console.log(user.password);  // Output: *********

user.password = "123";  // Output: Password must be at least 6 characters long!
user.password = "newPass123";  
console.log(user.password);  // Output: **********
```

---

## 🏗️ **6. Inheritance in TypeScript**

👉 **Inheritance** allows a class to inherit properties and methods from another class using the `extends` keyword.

```typescript
class Animal {
  name: string;

  constructor(name: string) {
    this.name = name;
  }

  makeSound(): void {
    console.log(`${this.name} makes a sound! 🐾`);
  }
}

// Dog class inherits from Animal class
class Dog extends Animal {
  bark(): void {
    console.log(`${this.name} barks loudly! 🐶`);
  }
}

let myDog = new Dog("Buddy");
myDog.makeSound();  // Output: Buddy makes a sound! 🐾
myDog.bark();  // Output: Buddy barks loudly! 🐶
```

✅ **Explanation:**
- `Dog` inherits `makeSound()` from `Animal`.
- `Dog` also has its own method `bark()`.

---

## 📚 **7. Method Overriding**

👉 A subclass can **override** a method from the parent class.

```typescript
class Bird {
  fly(): void {
    console.log("Bird is flying! 🕊️");
  }
}

class Eagle extends Bird {
  fly(): void {
    console.log("Eagle flies high in the sky! 🦅");
  }
}

let myBird = new Eagle();
myBird.fly();  // Output: Eagle flies high in the sky! 🦅
```

✅ **Explanation:**
- `Eagle` overrides the `fly()` method of `Bird`.

---

## 🛠️ **8. Abstract Classes**

👉 **Abstract classes** define a blueprint that other classes must follow.

```typescript
abstract class Shape {
  abstract getArea(): number;

  displayArea(): void {
    console.log(`The area is ${this.getArea()} square units.`);
  }
}

class Circle extends Shape {
  radius: number;

  constructor(radius: number) {
    super();
    this.radius = radius;
  }

  getArea(): number {
    return 3.14 * this.radius * this.radius;
  }
}

let myCircle = new Circle(5);
myCircle.displayArea();  // Output: The area is 78.5 square units.
```

✅ **Explanation:**
- `Shape` is an abstract class.
- `Circle` implements `getArea()` from `Shape`.

---

## 🕹️ **9. Static Properties and Methods**

👉 **Static properties and methods** belong to the class, not the object.

```typescript
class MathUtils {
  static PI: number = 3.14;

  static calculateArea(radius: number): number {
    return this.PI * radius * radius;
  }
}

console.log(MathUtils.PI);  // Output: 3.14
console.log(MathUtils.calculateArea(5));  // Output: 78.5
```

✅ **Explanation:**
- `PI` and `calculateArea()` are static and can be accessed without creating an object.

