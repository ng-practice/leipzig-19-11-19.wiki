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
|When nothing is given, it yields an empty list.|
|When a number is given, it yields an empty list.|

## Form

- Write a test for `todo-quick-add.component.ts`

| Test Cases |
|-|
| When no text is given, it disables the "ADD"-button  |
| When a text is given, it enables the "ADD"-button |

### Hints

```ts
// todo-quick-add.component.spec.ts

// How to insert a value in a text input field
textInput.value = 'some text value';
textInput.dispatchEvent(new Event('input'));
fixture.detectChanges();
```

## HTTP

- Write a test for `todos.service.ts`

| Test Cases |
|-|
| When the API provides todos, it renders the given amount of todos.  |
| When the API raises an error, it yields an error message. |

### Hints

```ts
// Mock an error reponse
httpMock.expectOne('/test').flush(
  { 'data': 'hello world' },
  { status: 500, statusText: 'Server error' } 
);

// Check for error in test
service.query().subscribe({ error: res => {
  expect(res.error.data).toEqual('hello world');
  done();
}})

```

## Navigation

- Write a test for `todos.component`

| Test Cases |
|-|
| When the pencil-icon is clicked, it navigates to the edit-page. |