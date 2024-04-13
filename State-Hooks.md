## 1. useState
useState is a React Hook that lets you add a [state variable](https://react.dev/learn/state-a-components-memory) to your component.
```jsx
const [state, setState] = useState(initialState)
```

useState returns an array with exactly two values:

* The current state. During the first render, it will match the initialState you have passed.
* The [set function](https://react.dev/reference/react/useState#setstate) that lets you update the state to a different value and trigger a re-render.

### Caveats
1. useState is a Hook, so you can only call it at the top level of your component or your own Hooks. You can’t call it inside loops or conditions
1. In Strict Mode, React will call your initializer function twice in order to [help you find accidental impurities.](https://react.dev/reference/react/useState#my-initializer-or-updater-function-runs-twice) This is development-only behavior and does not affect production.
1. The set function only updates the state variable for the next render. If you read the state variable after calling the set function, [you will still get the old value](https://react.dev/reference/react/useState#ive-updated-the-state-but-logging-gives-me-the-old-value) that was on the screen before your call.
1. React [batches state updates.](https://react.dev/learn/queueing-a-series-of-state-updates) It updates the screen after all the event handlers have run and have called their set functions. This prevents multiple re-renders during a single event. In the rare case that you need to force React to update the screen earlier, for example to access the DOM, you can use [flushSync.](https://react.dev/reference/react-dom/flushSync)
1. While updating objects & arrays in React, you should replace it rather than mutate your existing objects. `form.firstName = 'Taylor';` -WRONG
1. Replace Objects & Arrays - `setForm({
  ...form,
  firstName: 'Taylor'
});`
1. Avoiding recreating the initial state- `const [todos, setTodos] = useState(createInitialTodos());`
1. Although the result of createInitialTodos() is only used for the initial render, you’re still calling this function on every render. This can be wasteful if it’s creating large arrays or performing expensive calculations.
To solve this, you may pass it as an initializer function to useState instead: `const [todos, setTodos] = useState(createInitialTodos);`
1. You can reset a component’s state by passing a different key to a component.When the key changes, React re-creates the Form component (and all of its children) from scratch, so its state gets reset.
1.  you might want to change a state variable when a prop changes - use `useMemo`, other states, props if possible, pass a key to your component, If it doesn't apply - use the pattern
```jsx
export default function CountLabel({ count }) {
  const [prevCount, setPrevCount] = useState(count);
  const [trend, setTrend] = useState(null);
  if (prevCount !== count) {
    setPrevCount(count);
    setTrend(count > prevCount ? 'increasing' : 'decreasing');
  }
  return (
    <>
      <h1>{count}</h1>
      {trend && <p>The count is {trend}</p>}
    </>
  );
}

```
11.  If you call the following, it will only update to 43, not 45
 ```jsx
  setAge(age + 1); // setAge(42 + 1)
  setAge(age + 1); // setAge(42 + 1)
  setAge(age + 1); // setAge(42 + 1)

// To solve this problem, you may pass an updater function to setAge instead of the next state:

  setAge(a => a + 1); // setAge(42 => 43)
  setAge(a => a + 1); // setAge(43 => 44)
  setAge(a => a + 1); // setAge(44 => 45)
```

### Code examples


```jsx

 // Number
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <button onClick={handleClick}>
      You pressed me {count} times
    </button>
  );
}


// TextField

export default function MyInput() {
  const [text, setText] = useState('hello');

  function handleChange(e) {
    setText(e.target.value);
  }

  return (
    <>
      <input value={text} onChange={handleChange} />
      <p>You typed: {text}</p>
      <button onClick={() => setText('hello')}>
        Reset
      </button>
    </>
  );
}


// Checkbox

export default function MyCheckbox() {
  const [liked, setLiked] = useState(true);

  function handleChange(e) {
    setLiked(e.target.checked);
  }

  return (
    <>
      <label>
        <input
          type="checkbox"
          checked={liked}
          onChange={handleChange}
        />
        I liked this
      </label>
      <p>You {liked ? 'liked' : 'did not like'} this.</p>
    </>
  );
}

// Form

export default function Form() {
  const [name, setName] = useState('Taylor');
  const [age, setAge] = useState(42);

  return (
    <>
      <input
        value={name}
        onChange={e => setName(e.target.value)}
      />
      <button onClick={() => setAge(age + 1)}>
        Increment age
      </button>
      <p>Hello, {name}. You are {age}.</p>
    </>
  );
}

// Objects

export default function Form() {
  const [form, setForm] = useState({
    firstName: 'Barbara',
    lastName: 'Hepworth',
    email: 'bhepworth@sculpture.com',
  });

  return (
    <>
      <label>
        First name:
        <input
          value={form.firstName}
          onChange={e => {
            setForm({
              ...form,
              firstName: e.target.value
            });
          }}
        />
      </label>
      <label>
        Last name:
        <input
          value={form.lastName}
          onChange={e => {
            setForm({
              ...form,
              lastName: e.target.value
            });
          }}
        />
      </label>
      <label>
        Email:
        <input
          value={form.email}
          onChange={e => {
            setForm({
              ...form,
              email: e.target.value
            });
          }}
        />
      </label>
      <p>
        {form.firstName}{' '}
        {form.lastName}{' '}
        ({form.email})
      </p>
    </>
  );
}

```

## 2. useReducer

useReducer is a React Hook that lets you add a [reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer) to your component.

```jsx
const [state, dispatch] = useReducer(reducer, initialArg, init?)


import { useReducer } from 'react';

function reducer(state, action) {
  // ...
}

function MyComponent() {
  const [state, dispatch] = useReducer(reducer, { age: 42 });
  // ...
```
### Parameters 

**1. reducer**

The reducer function that specifies how the state gets updated. It must be pure, should take the state and action as arguments, and should return the next state. State and action can be of any types.

**2. initialArg**

The value from which the initial state is calculated. It can be a value of any type. How the initial state is calculated from it depends on the next init argument.

**3. optional init**

The initializer function that should return the initial state. If it’s not specified, the initial state is set to initialArg. Otherwise, the initial state is set to the result of calling init(initialArg).

### Returns 
useReducer returns an array with exactly two values:

* The current state. During the first render, it’s set to init(initialArg) or initialArg (if there’s no init).
* The [dispatch function](https://react.dev/reference/react/useReducer#dispatch) that lets you update the state to a different value and trigger a re-render.

**dispatch function**

The dispatch function returned by useReducer lets you update the state to a different value and trigger a re-render. You need to pass the action as the only argument to the dispatch function:

```jsx
const [state, dispatch] = useReducer(reducer, { age: 42 });

function handleClick() {
  dispatch({ type: 'incremented_age' });
  // ...

```

### Caveats

1. useReducer is very similar to [useState](https://react.dev/reference/react/useState), but it lets you move the state update logic from event handlers into a single function outside of your component
1. In [Strict Mode](https://react.dev/reference/react/StrictMode), React will call your reducer and initializer functions twice. This shouldn’t break your code.This development-only behavior helps you [keep components pure.](https://react.dev/learn/keeping-components-pure) React uses the result of one of the calls, and ignores the result of the other call. As long as your component, initializer, and reducer functions are pure, this shouldn’t affect your logic
1. Avoiding recreating the initial state 
```jsx
//avoid 
 const [state, dispatch] = useReducer(reducer, createInitialState(username));

// right way - This example passes the initializer function, so the createInitialState function only runs during initialization.
// It does not run when component re-renders, such as when you type into the input.

 const [state, dispatch] = useReducer(reducer, username, createInitialState);
```


### Code examples

```jsx

import { useReducer } from 'react';

function reducer(state, action) {
  switch (action.type) {
    case 'incremented_age': {
      return {
        name: state.name,
        age: state.age + 1
      };
    }
    case 'changed_name': {
      return {
        name: action.nextName,
        age: state.age
      };
    }
  }
  throw Error('Unknown action: ' + action.type);
}

const initialState = { name: 'Taylor', age: 42 };

export default function Form() {
  const [state, dispatch] = useReducer(reducer, initialState);

  function handleButtonClick() {
    dispatch({ type: 'incremented_age' });
  }

  function handleInputChange(e) {
    dispatch({
      type: 'changed_name',
      nextName: e.target.value
    }); 
  }

  return (
    <>
      <input
        value={state.name}
        onChange={handleInputChange}
      />
      <button onClick={handleButtonClick}>
        Increment age
      </button>
      <p>Hello, {state.name}. You are {state.age}.</p>
    </>
  );
}

```

## Comparing useState & useReducer
 
* Code size: Generally, with useState you have to write less code upfront. With useReducer, you have to write both a reducer function and dispatch actions. However, useReducer can help cut down on the code if many event handlers modify state in a similar way.

* Readability: useState is very easy to read when the state updates are simple. When they get more complex, they can bloat your component’s code and make it difficult to scan. In this case, useReducer lets you cleanly separate the how of update logic from the what happened of event handlers.

* Debugging: When you have a bug with useState, it can be difficult to tell where the state was set incorrectly, and why. With useReducer, you can add a console log into your reducer to see every state update, and why it happened (due to which action). If each action is correct, you’ll know that the mistake is in the reducer logic itself. However, you have to step through more code than with useState.

* Testing: A reducer is a pure function that doesn’t depend on your component. This means that you can export and test it separately in isolation. While generally it’s best to test components in a more realistic environment, for complex state update logic it can be useful to assert that your reducer returns a particular state for a particular initial state and action.

### To convert from useState to useReducer:
* Dispatch actions from event handlers.
* Write a reducer function that returns the next state for a given state and action.
* Replace useState with useReducer.
* Reducers require you to write a bit more code, but they help with debugging and testing.
* Reducers must be pure.
* Each action describes a single user interaction.
* Use Immer if you want to write reducers in a mutating style.