1. Introduce NgRx

You should have an understanding of Redux now.
It is time to plug it into our Angular application.

## Instrument @ngrx/schematics

The team of _ngrx/platform_ did a great job providing some tooling that scaffolds the needed files for us.
Please run the following command to add the Store to your project.

```bash
ng g store State --root --module ./app.module --spec false
```

Have a look at the files that are created for you.
Your instructor will tell you which meaning each file has.

# 2. Add a NgRx Feature

NgRx can have a decentralized setup.
You can set up a `Feature` for each `@NgModule`.

Since we deal with todos in this project we need to add an own module.
Create a _NgModule_ named **TodosModule** and add a feature to it.

```bash
ng g feature todos/todos --module todos/todos.module --group --spec false
```

The following files should be created inside `todos/`.

```bash
todos/
|- actions/
   |- todos.actions.ts
|- effects/
   |- todos.effects.ts
|- reducers/
   |- todos.reducer.ts
|- ...
```

By creating a new feature you already enhance the application state.

![state-hierarchy](./assets/task-board-state-1.png)

**🎉 Congratulations** you are all set to start with the real implementation of your todos.

# 3. Model State for Todos

The Store is the place where we need to manage our todos.
We need to specify this part of the store using an _Interface_.

We call it `TodosSlice` because this is just a part of the whole store.
You will see that we will deal with a lot of _State_ interfaces.
It is cool to have an own suffix for the concrete state of todos 😉.

```ts
/* todos.reducer.ts */
export interface TodosSlice {
  entities: { [guid: string]: Todo };
}

const initialValue: TodosSlice = {
  entities: {}
};
```

You can introduce the following type for a _Todo_.

```ts
export interface Todo {
  guid: string;
  title: string;
  text: string;
  isComplete: boolean;
  isInProgress: boolean;
  isFavorite: boolean;
}
```

> **Think!** Why did we introduce a dictionary for todos by specifying `[guid: string]: Todo`?

# 4. Create a Todo

The good news is that the hardest part is done!
Yes, I mean it.
Setting up the NgRx store can be a bit annoying.
You have to deal with a lot of files.
But trust me.
You will get used to it.
It is like training.
If you practice NgRx you will get quicker and quicker.

## Dispatch the Action

To store a todo inside the store we need to dispatch an action transporting the needed information and the semantics that we wish to create a new todo.

- Create a Dumb Component (e.g. `todos/quick-add`)that provides a new Todo instance.
  - `ng g c todos/quick-add --spec false`
- Let a Smart Component consume that todo and dispatch an action having the type `[Todos] Create new Todo`

![Smart & Dumb Component Relation](./assets/smart-dumb-component-relation.png)

```ts
/* Inside Smart Component */
constructor(private _store: Store<State>) {}

addTodo(Todo) {
  this._store.dispatch(/* { type, payload } */)
}
```

### Hint

The package [ts-guid](https://www.npmjs.com/package/ts-guid) helps you to generate a guid to make your todo unique.

```ts
import { newGuid } from 'ts-guid';
const guid = newGuid();
```

> You may ask: _"How should I know that an action was dispatched?"_
> There is an extension for both [Firefox][redux-ff]
> and [Chrome][redux-gc] that show you all
> dispatched actions and even more. Check it out!

[redux-ff]: https://addons.mozilla.org/en-US/firefox/addon/remotedev/
[redux-gc]: https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd

## Use an Action Creator

Good, you have dispatched your first actions.
We can do a little bit better at this point.

Dispatching an action inline is not reusable.
That's why we introduce an _Action Creator_.

- Add the Action CreateTodo having a type and a payload of type _Todo_.

```ts
/* todos.actions.ts */
export enum TodosActionTypes {
  Create = '[Todos] Create new Todo'
}

export class CreateTodo {
  readonly type = TodosActions.Create;

  constructor(public payload: Todo) {}
}

export type TodoboardActions = LoadTodoboards | CreateTodo;
```

## Handle Action

There is one final step to make a real change to your state.

- Implement the reducer function and add the dispatched todo to the state.

```ts
/* todos.reducer.ts */
export function reducer(slice = initialValue, action: TodosActionUnion) {
  switch (action.type) {
    case TodosActionTypes.Create:
      return {
        ...slice,
        entities: {
          ...slice.entities,
          [action.payload.guid]: action.payload
        }
      };
  }
}
```

## Connect Reducer with the Store

This is the last step to wire everything up.
Your store need to know about your new reducer.
Therefore you have to register the reducer function and
the state slice you have defined.

- Place an `index.ts` next to the `todos.reducer.ts`
- Add the interfaces and configure the `ActionReducerMap`
- Export the `reducers` object and pass it to the ngrx feature being configured in `todos.module.ts`

```ts
// todos/reducers/index.ts

import { ActionReducerMap } from '@ngrx/store';
import * as fromRoot from '../../../reducers';
import * as fromTodos from './todos.reducer';

/* You will consolidate all future state slices in this interface */
export interface TodoboardState {
  todos: fromTodos.Slice;
}

/* This interface is needed since "todos" is the name of the feature we have generated before */
export interface State extends fromRoot.State {
  todos: TodoboardState;
}

export const reducers: ActionReducerMap<TodoboardState> = {
  todos: fromTodos.reducer
};
```

Notice that you now have added two additional interfaces.
It looks complicated but we really need them to be able to have a strongly
typed access to the store data.

Please find the current structure of your store in the image below.

![state-hierarchy](./assets/task-board-state-2.png)

```ts
// todos/todos.module.ts
import * as fromTodoboard from './reducers';
/* ... */

@NgModule({
  imports: [
    StoreModule.forFeature('todos', fromTodoboard.reducers)
    /* ... */
  ]
  /* ... */
})
export class TodoboardModule {}
```

> If you think _"Wow that was a tough todo to do. 🤷‍"_ you are totally right.
> At the beginning it is hard but we get type safety in return minimizing runtime errors.
> An this is what makes our customers happy. 👍

# 5. Display created Todos

Sick of starring at the Redux Developer Tools?
Than let's bind our entities to the view!

- Use the `Store` to select all created todos.
- Generate a Component representing a single todo.

```ts
import { Store, select } from '@ngrx/store';
/* ... */
this.todos$ = this._store.pipe(select(state => /* select todos */));
```

# 6. Reducer - 🔬 Test what you have done

Time to take a deep breath and to relax while writing a test. 🏝

- Implement the following unit tests
- Place the test file next to the todos.reducer.
- The test file should have the name `todos.reducer.spec.ts`
- Execute the test with the commands `npm test` or `npm test -- --watch`

```ts
// todos.reducer.spec.ts

describe(`${TodosActionTypes.Create}`, () => {
  describe(`When the action is raised`, () => {
    it('should a new todo to the state', () => {});
  });

  describe('When no guid is passed', () => {
    it('should add no todo', => {});
  });
});
```

# 🌟 Allow Todo to be in progress or to be done

# 7. Save Todo in Database

It is time to connect our App with the Backend.
Therefore we introduce _Effects_ handling asynchronous operations.

![Redux Effect Flow](./assets/redux-effect-flow.png)

- Generate a service that executes a POST-Request
- Add a new Effect creating a Todo
- Add _EffectsModule_ to your Module
- Reference the the Effect-Class using `EffectsModule.foreFeature()`

```ts
// todos.effects.ts

/* ... */
@Effect loadAll = this.actions$.pipe(
  ofType(EffectsActionTypes.Create),
  switchMap(action => this._yourTodosService.loadAll()),
  map(todos => new LoadAllSuccess(todos))
)
```

## Hint

- The Angular Service can be added like so

  - `ng g service todos/lib/api-todos`

  ```ts
  // api-todos.service.ts

  /* ... */

  create(todo: Todo): Observable<Todo> {
    return this._http.post('http://localhost:3000/todos')
  }
  ```

- The Action `[Todos] Create new Todo` is now handled by the _Effect_
- You may want to rename this Action to _[Todos/**API**] Create new Todo_ to indicate that this action triggers an asynchronous operation.
- Introduce a new Action `[Todos] Create new Todo succeeded` that is handled by the reducer.
- In this sample we want to add a Todo to the Store when the backend call succeeded.

# 8. Load Todo from Database

- Add an Effect that is triggered when the Todoboard is displayed
- Load the Todos from the Database using the Service `ApiTodosService`
- Write the loaded Todos to the Store

## Hint

- Two Actions are needed to achieve this goal
  - `[Todos/API] Load all Todos`
  - `[Todos/API] Load all Todos succeeded`
- Use the LifeCycle Hook `ngOnInit` of `TodoboardComponent` to dispatch the action `[Todos/API] Load all Todos`

# 9. Effects - 🔬 Test what you have done

You can never know if an asynchronous operation succeeds or fails.
That's why it is important that you prepare your app for both scenarios.
A test is the perfect instrument to build a robust application.

Writing tests for an Effect comes with a complex setup.
You need to mock different streams.

But don't worry.
The library `rxjs-marbles` gets you covered.
It provides helpers to create streams based on a DSL (see [Documentation][rxjs-marble-testing]).
This API is a bit complex.
The following example will demonstrate you how everything works.

[rxjs-marble-testing]: https://github.com/ReactiveX/rxjs/blob/master/doc/marble-testing.md

- Please add the following test creating a new todo

- Study the code and clarify any questions

- **Add a test** for the effect that loads all todos

```ts
import { TestBed } from '@angular/core/testing';
import { Actions } from '@ngrx/effects';
import { provideMockActions } from '@ngrx/effects/testing';
import { Observable, of } from 'rxjs';
import { ApiTodos } from '../../lib';
import { Todo } from '../../models';
import {
  CreateTodo,
  CreateTodoSucceeded,
  TodoboardActionTypes
} from '../actions/todos.actions';
import { TodoboardEffects } from './todos.effects';

import { marbles } from 'rxjs-marbles/jest';

describe('Todoboard Effects', () => {
  describe(`${TodoboardActionTypes.Create}`, () => {
    let effects: TodoboardEffects;
    let actions$: Observable<any>;
    let apiTodos: ApiTodos;

    beforeEach(() => {
      TestBed.configureTestingModule({
        providers: [
          TodoboardEffects,
          provideMockActions(() => actions$),
          {
            provide: ApiTodos,
            useFactory: () => ({ create: () => of() })
          }
        ]
      });

      effects = TestBed.get(TodoboardEffects);
      actions$ = TestBed.get(Actions);
      apiTodos = TestBed.get(ApiTodos);
    });

    describe('When action is raised', () => {
      it(
        'should add a todo',
        marbles(m => {
          const todo = { guid: '123' } as Todo;
          const action = new CreateTodo(todo);
          const completion = new CreateTodoSucceeded(todo);

          actions$ = m.hot('-a', { a: action });
          apiTodos.create = jest.fn(() => m.cold('---t', { t: todo }));

          const expected = m.cold('----c', { c: completion });

          m.expect(effects.create).toBeObservable(expected);
        })
      );
    });
  });
});
```

# 🌟 Error Handling

Network requests can fail.
We need to inform the user that something unexpected
happened.

- Trigger an action if the the todos could not be loaded successfully
- Store the error in the Store and show the error to the user.

## Hint

- The action could be named
  - `[Todos/API] Error while loading all Todos`

# 🌟 Favor & Disfavor a Todo

Add further Effects that allow the user to favor or disfavor certain todos.

## Hint

- Action Names
  - `[Todos/API] Favor single Todo`
  - `[Todos/API] Favor single Todo succeeded`
  - `[Todos/API] Disfavor single Todo`
  - `[Todos/API] Disfavor single Todo succeeded`

# 10. Select todos more efficiently

- Instrument `createFeatureSelector` and `createSelector` to generate queries selecting data from your store.
- Create a selector providing an Array of Todos.
- Use the selector inside your component

```ts
// todos/reducers/index.ts
import { createFeatureSelector, createSelector } from '@ngrx/store';

// ...

const visitTodos: State<> = createFeatureSelector('todos');
const all = createSelector(visitTodoboard, slice =>
  Object.values(slice.entities)
);
```

```ts
// In you component

// Before
this._store.pipe(select(state => state.todos.entities));

// After
import { all } from './reducers/todos.reducer';
this._store.pipe(select(all));
```

# 10. Secure your store

It is important that your Store is readonly.
Until now there is no guard that informs us if we accidentally mutate the state
(_Methods that potentially mutate state are: e.g.
Array.<sort|forEach|push|pop>, overriding properties directly_).

To ensure immutability we can use an extension for our store, that
deep freezes every object.
This leads into errors if you try to write directly to the store.

- Add the meta reducer `ngrx-store-freeze` to to your store.

```ts
// app/reducers/index.ts
import { storeFreeze } from 'ngrx-store-freeze';

// ...

export const metaReducers: MetaReducer<State>[] = !environment.production
  ? [storeFreeze]
  : [];
```

> ⏳ A deep freeze decreases runtime performance.
> That's `storeFreeze` is only activated in _Angular's Development Mode_.

> 🚨 Your store is secure now.
> If somehow the state gets mutated an error will be thrown in the
> `console`.

# 11. Display Todo Details

- Add a page that allows to edit one todo
- Add the `RouterState` to your Store
- Copy the CustomSerializer from the [ngrx-docs][custom-router-state-serializer]
  and provide it as service inside your `app.module.ts`.
  You need to override the `RouterStateSerializer`
  
  _⚠️ The approach shown in the docs may not work right now since it references
  to the next released that hasn't been published yet. **Have a look to the snippet in the 3rd step for a running example.**_
- **1st** Enhance the State definition
- **2nd** Create a selector providing route data (This replaces `Activated Route`)
- **3rd** Add the `StoreRouterConnectingModule` to your `AppModule`
- **4th** Create a selector to get the todo by the current route parameter
- **5th** Use the created selector in `TodoDetailComponent`

> ℹ️ You will find the needed **RouteStateSerializer** here: [API-Docs][custom-router-state-serializer].

[custom-router-state-serializer]: https://github.com/ngrx/platform/blob/master/docs/router-store/api.md#custom-router-state-serializer

## 1st

This time we enhance the root state by adding the router to it.

```ts
// app/reducers/index.ts

import {
  ActionReducerMap,
  createFeatureSelector,
  createSelector
} from '@ngrx/store';
import { RouterStateUrl } from './router-state-url';

export interface State {
  router: fromRouter.RouterReducerState<RouterStateUrl>;
}

export const reducers: ActionReducerMap<State> = {
  router: fromRouter.routerReducer
};
```

## 2nd

Instead of using `ActiveRoute` in our Component we can make use of a selector.
Therefore we create a feature selector for the router state and access the state
with a second selector.

```ts
// reducers/index.ts
const visitRouter = createFeatureSelector<
  fromRouter.RouterReducerState<RouterStateUrl>
>('router');

export const activatedRoute = createSelector(
  visitRouter,
  router => router.state
);
```

## 3rd

To synchronize the navigation state with the store you need to import the
`StoreRouterConnectingModule` to `app.module.ts`.

```ts
// app.module.ts

import {
  RouterStateSerializer,
  StoreRouterConnectingModule
} from '@ngrx/router-store';
import { StoreDevtoolsModule } from '@ngrx/store-devtools';

import { CustomSerializer } from './reducers/custom-serializer';
/* ... */

@NgModule({
  declarations: [AppComponent],
  imports: [
    /* ... */
    StoreModule.forRoot(reducers, { metaReducers }),
    StoreRouterConnectingModule
    /* ... */
  ],
  providers: [
    {
      provide: RouterStateSerializer,
      useClass: CustomSerializer
    }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

## 4th

Now you are ready to combine both the todos entities and the route data.

```ts
// todos/reducers/index.ts
import * as fromRoot from '../../reducers';

/* ... */

export const entities = createSelector(visitTodoboard, t => t.todos.entities);

export const currentTodo = createSelector(
  fromRoot.activatedRoute,
  entities,
  (route, todos) => todos[route.params.guid]
);
```

## 5th

Finally you just need to use the selector for the current todo inside your
details component.

```ts
// todos/containers/todoobard-details=todos-details.component.ts

/* ... */

@Component({
  /* ... */
})
export class TodoDetailsComponent {
  todo$: Observable<Todo>;

  constructor(private _store: Store<fromTodoboard.State>) {
    this.todo$ = this._store.pipe(select(fromTodoboard.currentTodo));
  }
  /* ... */
}
```

> **Very well done. 👏👏**
>
> Once again, this was a tough todo.
> Please keep in mind that this was a one time setup.
> Now you have access to the route state information
> whenever and wherever you need them.

# 12. Refactor your Reducer

Honestly, we do not deal with many actions.
Nevertheless, the reducer function in `todos.reducer.ts` has a high complexity.
What if we could tidy this up a bit?
**Luckily**, we can!

The library **@ngrx/entity** provides useful typing and mutation helpers.

- Integrate @ngrx/entity
- Use the interface `EntityState<T>` to define your state slice.
- Use the entity adapter to...
  - create the initial state for the reducer
  - create a single todos using `adapter.addOne`
  - set the todo entities using `adapter.addAll`

```ts
// todos.reducer.ts
import { EntityState, createEntityAdapter } from '@ngrx/entity';

export interface Slice extends EntityState<Todo> {}

export const adapter = createEntityAdapter<Todo>({
  // tell the entity adapter what the primary key is
  selectId: todo => todo.guid
});

const initialState = adapter.getInitialState();

export function reducer(slice = initialState, action: TodoboardActions): Slice {
  switch (action.type) {
    case TodoboardActionTypes.CreateSucceeded:
    /* change code to use adapter.addOne(action.payload, slice) */

    case TodoboardActionTypes.LoadAllSucceeded:
    /* change code to use adapter.addAll(action.payload, slice) */

    default:
      return slice;
  }
}
```