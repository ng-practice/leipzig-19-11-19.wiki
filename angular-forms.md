## FormControl

- Import ReactiveFormsModue in TodosModule.
- Add a FormControl to `todo-quick-add.component.ts`.
- Bind the FormControl to the template.
- Make the text field required using the right validator.
- Disable The "Add"-Button when the input field is empty.
- Remove the template reference variable from the `<input>`-Element.

### Hints

```html
<!-- todo-quick-add.component.html -->
<input [formControl]="title"  />

<button [disabled]="title.invalid"></button>
```

```ts
// todo-quick-add.component.ts
import { FormControl, Validators } from '@angular/forms';
title = new FormControl('Some Value', Validators....);

emitCreate() {
  // only emit event if title-control is valid
}
```

## FormGroup




## FormBuilder