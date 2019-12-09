## FormControl

- Import ReactiveFormsModule from `@angular/forms` in TodosModule.
- Add a FormControl to `todo-quick-add.component.ts`.
- Bind the FormControl to the template.
- Make the text field required using the right validator.
- Disable The "Add"-Button when the input field is empty.
- Remove the template reference variable from the `<input>`-Element.

### Hints

```html
<!-- todo-quick-add.component.html -->
<input [formControl]="text"  />

<button [disabled]="text.invalid"></button>
```

```ts
// todo-quick-add.component.ts
import { FormControl, Validators } from '@angular/forms';
text = new FormControl('Some Value', /* use Validator */);

emitCreate() {
  // only emit event if title-control is valid
  this.create.emit(this.text.value)
}
```

## FormGroup

- Create a form to edit a Todo.
- Implement the form in `todo-edit.component.ts`.
- Prefill the form with the values coming from the API.
  - text (input type="text")
  - isDone (input type="checkbox")
- Write the changes to the API.
- Display a validation message if a field is not set as expected.
- Ensure that the changed todo is displayed in the list.

### Hints

```html
// Validation message
<small *ngIf="form.get('text').hasError('required')">The text is required.</small>
```

```ts
form = new FormGroup({
   isDone: new FormControl(false),
   text: new FormControl('', [
     Validators.minLength(2),
     Validators.maxLength(4)
   ])
 });
```

- You can print the current state of the form by printing it using the `json`-Pipe

  ```html
  {{ form.getRawValue() | json }}
  ```


## FormBuilder

- Simplify the form setup using the `FormBuilder`-service of Angular.

### Hints

```ts
// todo-edit.component.ts

constructor(private fb: FormBuilder) {}

this.fb.group({ 
  text: ['', /* ... */]
});
```