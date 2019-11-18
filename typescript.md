# TypeScript In Depth

## 1. Preparation | Warm up

- Create a directory somwhere on your system.
- Initialize npm (see the command in the code sample below).
- Start your preferred editor

```bash
# Somewhere in your system
mkdir typescript
cd typescript

# Inside typescript/
npm init -y

# Create a directory where all exercise will be saved
mkdir src

# Start VS Code
code .
```

## 2. TS Config | Basic configuration

- Create a file called `tsconfig.json` in _typescript/_.
- Add the following content to it

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es5"
  }
}
```

## 3. Hello TypeScript

- Create a directory `src/`.
- Inside `src/`, create another directory `1-welcome` containing an `index.ts` file
- Add the following code

```typescript
// src/1-welcome/index.ts

const greeting = 'Hello TypeScript';
console.log(greeting);
```

- Afterwards compile and run the code with `node`

```bash
# Transpile TypeScript to JavaScript
tsc ./src/1-welcome/index.ts

# Execute transpiled JavaScript-Source
node ./src/1-welcome/index.js
```

## 4. Basic Types | Simple Task List

- Create a directory `tasks/`.
- Inside the directory `tasks/`, create a file `index.ts`.
- Add the following properties to the `index.ts` and initialise them with some default values.
  - const _tasks_: any[]
  - const _id_: string
  - const _title_: string
  - const _text_: string
  - const _priority_ : number
  - const _isDone_: boolean
- Implement a method that takes all parameters above except of tasks.
- Create an object from the passed parameters.
- Add the created object to the list _tasks_.

```typescript
addTaskToList(id, title, text, ...) {
  const task = { ... };
  tasks.push(task);
}
```

## 5. Enum Introduction

- Create a directory `enum/`
- Inside the directory `enum/`, create a file `index.ts`
- Create an enum and log it’s values
- 👓 Have a look at the compiled code

```typescript
enum Priority {
  Low,
  Medium,
  High
}

console.log(Priority.Low);
```

## 6. Task List | Use an Enum

- Instead of passing a `number` introduce an Enum called `TaskPriority` having the values `Low`, `Medium`, `High`
- You may expect that the method `addTaskToList` breaks now, but it is not.
  Think about why your code still works.
- Write a method `getSortedDescByPriority` that takes the task array, that orders all tasks by priority.

## 7. Task List | String Enum

- Turn your number enum into a string enum
- Adjust `getSortedDescByPriority`to work with the new enum values. 
- _Hint:_ The string method `localeCompare` helps sorting

```typescript
// task-board/index.ts
enum TaskPriority {
  Low = 'Low',
  Medium = 'Medium',
  High = 'High'
}
```

## 9. Task | Introduce Interface

- Add an interface `Task`
- Add all known properties to it
- Use that interface everywhere in the code
  _ `addTaskToList`
  _ `getSortedDescByPriority` \* `dueDates`

## 10. Class

- Create the file `task-list.ts` inside `task-board/models` and add a class called `TaskList`.
- Add the method `addTaskToList` to that class.
- Add the method `getSortedDescByPriority` to that class.
- Make tasks a member of `TaskList`.
- Now `task-board/index.ts` should just use the API of `TaskList` and may do some `console.log`s.

## 11. Barrels

- Create an `index.ts` File in `task-board/models`.
- Export all the files from `models/` using your barrel.
- Simplify the import statements in your `task-board/index.ts`

```typescript
// task-board/models/index.ts
export * from './your-model.ts';
export * from './your-other-model.ts';
```

```typescript
// task-board/index.ts
import { TaskList, Task } from './models';

// Use TaskList API...
```

## 12. tsconfig | outDir

- Specify the `outDir` parameter in your `tsconfig.json`
- Compile the task-board source
  - `tsc --project ./src/task-board/tsconfig.json`
- Run the compiled code to see if everything still works fine.
  - `node ./src/task-board/dist`
- Finally, add `dist/` to your `.gitconfig`
  - You never want to commit and push the compilation result.