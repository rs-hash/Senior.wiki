REDUX, REDUX TOOLKIT, STATE MANAGEMENT, Immutable.js, Thunk, saga

# REDUX
* a single centralized place to contain the global state in your application, and specific patterns to follow when updating that state to make the code predictable.
* Redux is a JS library for predictable and maintainable global state management.
* Redux is a pattern and library for managing and updating application state, using events called "actions". It serves as a centralized store for state that needs to be used across your entire application, with rules ensuring that the state can only be updated in a predictable fashion.

## CONCEPT
* ### Redux is a library for managing global application state
> * Redux is typically used with the React-Redux library for integrating Redux and React together
> * Redux Toolkit is the recommended way to write Redux logic
* ### Redux uses a "one-way data flow" app structure
> * State describes the condition of the app at a point in time, and UI renders based on that state
> * When something happens in the app:
> > * The UI dispatches an action
> > * The store runs the reducers, and the state is updated based on what occurred
> > * The store notifies the UI that the state has changed
> * The UI re-renders based on the new state
* ### Redux uses several types of code
> * Actions are plain objects with a type field, and describe "what happened" in the app
> * Reducers are functions that calculate a new state value based on previous state + an action
> * A Redux store runs the root reducer whenever an action is dispatched

## REDUX EXAMPLE

Step-by-Step Breakdown
* User clicks a button: This triggers an action dispatch.
* Action is dispatched to the Redux store: The store receives the action.
* Store runs the reducer function: The reducer processes the action and updates the state.
* Store notifies subscribed UI components: The UI updates based on the new state.

```jsx
/*store.js*/

import { createStore } from 'redux';

// Initial state
const initialState = {
  count: 0,
};

// Reducer function
function counterReducer(state = initialState, action) {
  switch (action.type) {
    case 'counter/increment':
      return { count: state.count + 1 };
    default:
      return state;
  }
}

// Create Redux store
const store = createStore(counterReducer);

export default store;


/*Counter.jsx*/

import React from 'react';
import { useSelector, useDispatch } from 'react-redux';

const Counter = () => {
  const count = useSelector((state) => state.count);
  const dispatch = useDispatch();

  const handleIncrement = () => {
    dispatch({ type: 'counter/increment' });
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={handleIncrement}>Increment</button>
    </div>
  );
};

export default Counter;

/*App.jsx*/

import React from 'react';
import { Provider } from 'react-redux';
import store from './store';
import Counter from './Counter';

const App = () => {
  return (
    <Provider store={store}>
      <Counter />
    </Provider>
  );
};

export default App;



```
## REDUX TOOLKIT
The Redux Toolkit package is intended to be the standard way to write [Redux](https://redux.js.org/) logic.

### Redux

the data flow in Redux Toolkit involves

## Basics: 
* The `state`, the source of truth that drives our app;
* The `view`, a declarative description of the UI based on the current state
* The `actions`, the events that occur in the app based on user input, and trigger updates in the state

###  FLOW
* The current Redux application state lives in an object called the store . 
`const store = configureStore({ reducer: counterReducer })`
* dispatching actions using action creators `store.dispatch({ type: 'counter/increment' })`
* updating the store's state through reducers
* subscribing to changes in the store's state in components using the useSelector hook.  `const someState = useSelector((state) => state.sliceName.someKey);`
* This streamlined process simplifies state management and ensures that components always reflect the latest state from the Redux store

* State describes the condition of the app at a specific point in time
* The UI is rendered based on that state
* When something happens (such as a user clicking a button), the state is updated based on what occurred
* The UI re-renders based on the new state
* For Redux specifically, we can break these steps into more detail:

### Initial setup:
* A Redux store is created using a root reducer function
* The store calls the root reducer once, and saves the return value as its initial state
* When the UI is first rendered, UI components access the current state of the Redux store, and use that data to decide what to render. 
* They also subscribe to any future store updates so they can know if the state has changed.
### Updates:
* Something happens in the app, such as a user clicking a button
* The app code dispatches an action to the Redux store, like dispatch({type: 'counter/increment'})
* The store runs the reducer function again with the previous state and the current action, and saves the return value as the new state
* The store notifies all parts of the UI that are subscribed that the store has been updated
* Each UI component that needs data from the store checks to see if the parts of the state they need have changed.
* Each component that sees its data has changed forces a re-render with the new data, so it can update what's shown on the screen