**TYPESCRIPT:**

- **TypeScript** is an **open-source programming language** developed by **Microsoft** and its **superset of JavaScript**.
- It offers **static typing**, so we explicitly declare data type which helps catch errors **before running the code**.
- **Type inference** helps automatically determine data type if not declared.
- **Interfaces** & **Type alias** helps to define the structure of objects and ensure consistency.
- **Object-Oriented Programming Support**: Classes, inheritance, access modifiers (public, private, protected), abstract classes.
- **Compile-Time Error Checking,** not at runtime.
- Modern JavaScript Support (ES6+) and excellent tooling and IDE support, Intellisense.
- It is compiled into **(transpiled)** into plain JavaScript using typescript compiler which browsers and JavaScript engines understand.
- TypeScript configuration of a project is stored in tsconfig.json file. Compilation: .ts (TypeScript file) => tsc (tsc compiler) => .js (JavaScript file)
- Current version: v5.9 (Dec 2025)

---

Topics list:

1. Setup, compilation process, config file
2. Type inference, annotation, assertion
3. Arrays, tuples, functions
4. any, unknown, never
5. type vs interface
6. union and intersection
7. Type narrowing and guards
8. Built in utilities
9. Generics
10. Access modifiers - public, private, protected

React with TypeScript:

1. Prop types
2. Element types
3. Event types

---

COMPILER & COMPILATION PROCESS:

Compilation process: .ts file => .js file

Typescript compiler:

- All the type checking happens strictly at compile time, and it does not perform any runtime validation.
- Typescript works only during development and build process.
- During compilation from Typescript into Javascript, it performs type erasure which removes all the data type declarations.

---

- Type inference - Typescript understands data type automatically.
- Type annotation - we specify the data type explicitly
- Type assertion -

---

**QUESTIONS:**

1. How will you migrate a project from javascript to typescript?
2. How to setup react with typescript?
3. How to setup node with typescript?

Declaration merging vs intersection
