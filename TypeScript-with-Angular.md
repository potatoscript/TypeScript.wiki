## 🛠 **1. Setting Up an Angular Project with TypeScript** 🎯  

Before writing code, we need to **set up Angular**.  

### 📌 **Step 1: Install Node.js**  
Check if **Node.js** is installed:  
```sh
node -v
```
If not, download it from [nodejs.org](https://nodejs.org/).  

---

### 📌 **Step 2: Install Angular CLI**  
Run the following command:  
```sh
npm install -g @angular/cli
```
This installs the **Angular CLI**, which helps us create and manage Angular projects.  

---

### 📌 **Step 3: Create a New Angular Project**  
```sh
ng new my-angular-app
```
✔ Choose **Yes** for TypeScript strict mode.  

---

### 📌 **Step 4: Navigate into the Project and Start It**  
```sh
cd my-angular-app
ng serve
```
🎉 Your Angular app is now running at **http://localhost:4200/** 🚀  

---

## 🎨 **2. Understanding TypeScript in Angular**  

Angular uses TypeScript for:  
✔ **Components** 🏗️ (UI elements)  
✔ **Services** 🔧 (Business logic)  
✔ **Modules** 📦 (Project structure)  

### 📌 **Angular Component in TypeScript (Basic Example)**  
Open `src/app/app.component.ts` and modify it:  

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<h1>🚀 Hello, TypeScript with Angular!</h1>`,
  styles: [`h1 { color: purple; }`]
})
export class AppComponent {
  title: string = "Welcome to Angular!";
}
```
✔ `@Component` → Defines an Angular **component**  
✔ `title: string` → TypeScript ensures `title` is always a **string**  

---

## 🏗 **3. TypeScript Variables in Angular**  

In Angular, we use TypeScript to define **strongly typed variables**.  

### 📌 **Example: Define Variables in a Component**  
Modify `app.component.ts`:  

```ts
export class AppComponent {
  title: string = "Angular with TypeScript!";
  count: number = 5;
  isActive: boolean = true;

  constructor() {
    console.log(`Title: ${this.title}`);
  }
}
```
✔ **Type safety** prevents mistakes!  

---

## 🔄 **4. TypeScript Functions in Angular**  

Functions in Angular **handle actions** like button clicks.  

### 📌 **Example: Click Button to Update Text**  
Modify `app.component.ts`:  

```ts
export class AppComponent {
  title: string = "Hello, Angular!";
  
  changeTitle() {
    this.title = "Title Updated!";
  }
}
```

Modify `app.component.html`:  

```html
<h1>{{ title }}</h1>
<button (click)="changeTitle()">Click Me!</button>
```
🎯 **Now, clicking the button updates the title!**  

---

## 🎯 **5. TypeScript Interfaces in Angular**  

Interfaces define **the shape of data**.  

### 📌 **Example: Create a User Interface**  
Modify `app.component.ts`:  

```ts
interface User {
  name: string;
  age: number;
}

export class AppComponent {
  user: User = { name: "Lucy Berry", age: 25 };
}
```
✔ Ensures **user** follows the `User` structure!  

Modify `app.component.html`:  

```html
<p>Name: {{ user.name }}</p>
<p>Age: {{ user.age }}</p>
```
🎉 **Now, Angular displays user info!**  

---

## 🔗 **6. TypeScript Arrays in Angular**  

Arrays store **multiple values** in Angular.  

### 📌 **Example: Display a List of Users**  
Modify `app.component.ts`:  

```ts
interface User {
  name: string;
  age: number;
}

export class AppComponent {
  users: User[] = [
    { name: "Lucy", age: 25 },
    { name: "Berry", age: 30 },
    { name: "Alice", age: 28 }
  ];
}
```

Modify `app.component.html`:  

```html
<ul>
  <li *ngFor="let user of users">
    {{ user.name }} ({{ user.age }} years old)
  </li>
</ul>
```
🎯 **Now, Angular loops through the list and displays users!**  

---

## 🔄 **7. TypeScript Conditional Statements in Angular**  

### 📌 **Example: Show Message Based on Condition**  
Modify `app.component.ts`:  

```ts
export class AppComponent {
  isLoggedIn: boolean = false;
}
```

Modify `app.component.html`:  

```html
<p *ngIf="isLoggedIn">Welcome back!</p>
<p *ngIf="!isLoggedIn">Please log in.</p>
```
✔ **`*ngIf`** checks conditions in Angular templates!  

---

## 🔥 **8. TypeScript Services in Angular**  

Services store **logic and shared data**.  

### 📌 **Step 1: Create a Service**  
```sh
ng generate service user
```

### 📌 **Step 2: Define the Service**  
Modify `src/app/user.service.ts`:  

```ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class UserService {
  getUsers() {
    return [
      { name: "Lucy", age: 25 },
      { name: "Berry", age: 30 }
    ];
  }
}
```

### 📌 **Step 3: Use the Service in a Component**  
Modify `app.component.ts`:  

```ts
import { Component } from '@angular/core';
import { UserService } from './user.service';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  users: any[];

  constructor(private userService: UserService) {
    this.users = this.userService.getUsers();
  }
}
```
🎯 **Now, the service provides user data to the component!**  

---

## 🚀 **9. Best Practices in Angular with TypeScript**  

| ✅ Best Practice | 📌 Why? |
|-----------------|--------|
| **Use Interfaces for Data** | Ensures structured data. |
| **Use `ngIf` and `ngFor`** | Helps with conditional rendering. |
| **Use Services for Data Logic** | Keeps components clean. |
| **Enable TypeScript Strict Mode** | Prevents runtime errors. |
