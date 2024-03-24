### 1. Explain the differences between React hooks and lifecycle methods.

* React hooks are a set of functions provided by React to add stateful logic and side effects to functional components. 
* They were introduced in React 16.8 and allow developers to use state and other React features without writing a class. 
* Hooks can be only called in react function components and cannot be conditional and must be called at the top level of a function component or another custom hook.
* But the new `use` hook (React 19 canary) can be called within loops and conditional statements like if.
* Lifecycle methods are available only in class components and be used to manage state in various stages of the component's lifecycle.

### Hooks

### useState:
* The useState hook in React is used to manage state in functional components, while class components use this.state and this.setState() for state management.
* State updates using (useState functional components) setCount(newValue) do not merge state and replace the entire state object with the new value.
* State updates are done using this.setState({ ... }) ( class components ), which merges the new state with the existing state.
* useState: Generally considered more performant because it doesn't involve class instantiation overhead and functional components are optimized by React.
* Class Component: May have a slight performance overhead due to the class instantiation and lifecycle methods.

```jsx

/*useState hook*/
 const [count, setCount] = useState(0);
 <button onClick={() => setCount(count + 1)}>Increment</button>


/*class components state*/
 this.state = { count: 0 };
 <button onClick={() => this.setState({ count: this.state.count + 1 })}>Increment</button>
```
### UseState Caveats:

* The convention is to name state variables like [something, setSomething] using array destructuring.
* initialState: The value you want the state to be initially. It can be a value of any type, but there is a special behavior for functions. This argument is ignored after the initial render.
* If you pass a function as initialState, it will be treated as an initializer function. It should be pure, should take no arguments, and should return a value of any type. React will call your initializer function when initializing the component, and store its return value as the initial state
* useState returns an array with exactly two values: current state & set function
* The current state. During the first render, it will match the initialState you have passed.
* The [set function](https://react.dev/reference/react/useState#setstate) that lets you update the state to a different value and trigger a re-render.
* In Strict Mode, React will call your initializer function twice in order to [help you find accidental impurities.](https://react.dev/reference/react/useState#my-initializer-or-updater-function-runs-twice)
* If the new value you provide is identical to the current state, as determined by an [Object.is](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is) comparison, React will skip re-rendering the component and its children.
* React [batches state updates.](https://react.dev/learn/queueing-a-series-of-state-updates) It updates the screen after all the event handlers have run and have called their set functions. This prevents multiple re-renders during a single event. In the rare case that you need to force React to update the screen earlier, for example to access the DOM, you can use [flushSync.](https://react.dev/reference/react-dom/flushSync)
* Better to pass the initializer function, it is performant when compared to passing initializer state directly
```jsx
/*only runs during initialization. It does not run when component re-renders, such as when you type into the input.*/
const [todos, setTodos] = useState(createInitialTodos);

/*not optimized,  function runs on every render, such as when you type into the input */
const [todos, setTodos] = useState(createInitialTodos());
```
* You can reset a component’s state by passing a different key to a component

### useEffect: 
* The useEffect hook enables the management of side effects in functional components. It is used to perform actions after the component has rendered or to handle cleanup tasks when the component unmounts.
* useEffect is a hook in React that allows you to perform side effects in functional components. Side effects can include data fetching, subscriptions, manual DOM manipulation, and more.
* useEffect is similar to lifecycle methods like componentDidMount, componentDidUpdate, and componentWillUnmount in class components, but it's designed specifically for functional components.
* Functional Component (useEffect): You specify the dependencies in the dependency array. If the dependency array is empty ([]), the effect runs only once after the component mounts (like componentDidMount in class components). If you include dependencies, the effect runs whenever any of the dependencies change (like componentDidUpdate with specific conditions).
* Class Component (componentDidMount, componentDidUpdate): componentDidMount runs after the component mounts, componentDidUpdate runs after every update, and componentWillUnmount runs before the component unmounts.
* In functional components with useEffect, to access previous props or state, you can use the functional update form of useState or useRef hooks.

```jsx

const [prevProps, setPrevProps] = useState(null);
useEffect(() => {
    setPrevProps(props);
}, [props]);

```

useContext: The useContext hook provides a way to consume values from React's Context API within functional components. It allows you to access and update context values without using higher-order components or render props.

useReducer: The useReducer hook is an alternative to useState for managing complex state logic that involves multiple actions. It follows the same pattern as Redux reducers.

useCallback: The useCallback hook is used to memoize functions to prevent unnecessary re-renders when passing them down as props to child components.

useMemo: The useMemo hook is used to memoize the result of a function, preventing expensive calculations from being re-computed on every render.

useRef: The useRef hook is used to create mutable references that persist across renders. It is commonly used to access and manipulate DOM elements.

useImperativeHandle: The useImperativeHandle hook allows a parent component to interact with child components that are using forward refs.

useLayoutEffect: The useLayoutEffect hook is similar to useEffect, but it runs synchronously after all DOM mutations. It is useful when you need to measure or manipulate DOM elements before the browser repaints.

useDebugValue: The useDebugValue hook is used to display custom labels in React DevTools when inspecting hooks.
