## Preperation

- Install Jest
  ```bash
  npm install -D @co-it/schematics
  ng g @co-it/schematics:jest
  ```

- Ensure Jest is running by executing the existing tests (It is assumed that some tests fail)
  ```bash
  npm test
  ```

## Pipe

- Write a test for `sort-by-text.pipe.ts`

| Test Cases |
|-|
|When an unsorted list is given, it yields a sorted list by alphabet. |
|When noting is given, it yields an empty list.|
|When a number is given, it yields an empty list.|

## Form

- Write a test for `todo-quick-add.component.ts`

| Test Cases |
|-|
| When no text is given, the "Add"-button is disabled. |
| When a text is given, the "Add"-button is enabled. |


## Delete Book

## Update Book