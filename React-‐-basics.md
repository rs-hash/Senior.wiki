### Basics 

* The main principle behind React is the concept of a virtual DOM (Document Object Model). React maintains a lightweight representation of the actual DOM in memory, known as the virtual DOM. When there are changes to the state of a component, React efficiently updates the virtual DOM and then performs a diffing algorithm to identify the minimal set of changes required to update the actual DOM. This approach results in faster and more efficient rendering of UI changes.

* React promotes a component-based architecture, where the UI is broken down into reusable components. Each component encapsulates its own logic and state, making it easier to develop, test, and maintain. Components can be composed together to build complex UI structures.

* React utilizes JSX (JavaScript XML), a syntax extension that allows developers to write HTML-like code directly within JavaScript. This combination of JavaScript and HTML-like syntax makes the code more expressive and readable.

* React is often used in conjunction with other libraries or frameworks such as Redux for state management, React Router for routing, and Axios for making HTTP requests. It is also commonly used in combination with tools like Babel and Webpack for transpiling and bundling the code.

### features

* **Component-Based Architecture**: React encourages a modular approach to building UIs through its component-based architecture. Components are self-contained, reusable pieces of code that encapsulate their own logic, state, and rendering. This promotes code reusability, separation of concerns, and a structured approach to building complex UIs.

* **Virtual DOM**: React utilizes a virtual representation of the actual DOM called the Virtual DOM. The Virtual DOM is a lightweight copy of the real DOM tree. React efficiently updates and re-renders the Virtual DOM based on changes in the component's state. It then performs a diffing algorithm to identify the minimal set of changes needed to update the actual DOM, resulting in optimized rendering and improved performance.

* **JSX**: JSX is a syntax extension for JavaScript that allows you to write HTML-like code directly within JavaScript. It provides a declarative and intuitive way to define the structure and appearance of components. JSX is compiled into regular JavaScript functions by tools like Babel, enabling React to render components to the Virtual DOM.

* **Unidirectional Data Flow**: React follows a one-way data flow or unidirectional data flow. Data flows from parent components to child components as props. Child components cannot directly modify the data received from parents. Instead, they communicate with parents through callbacks to trigger state updates. This approach enhances predictability, debugging, and maintainability of the application.

* **React Hooks**: Introduced in React 16.8, React Hooks provide a way to use state and other React features in functional components without writing class components. Hooks, such as useState and useEffect, allow developers to manage component state and handle side effects in a more concise and readable manner.

* **Server-Side Rendering (SSR)**: React supports server-side rendering (SSR), enabling the rendering of React components on the server before sending them to the client. SSR enhances initial load time, improves SEO, and provides a better user experience.

* **React Native**: React Native is a framework built upon React that enables developers to build native mobile applications using JavaScript. It allows for code sharing between web and mobile platforms, providing a cross-platform development experience.

### JSX

1. JSX stands for JavaScript XML.
1. JSX allows us to write HTML in React.
1. JSX makes it easier to write and add HTML in React.
1. JSX allows us to write HTML elements in JavaScript and place them in the DOM without any createElement() and/or appendChild() methods.
1. JSX converts HTML tags into react elements.

It is an extension of JavaScript syntax that allows you to write HTML-like code directly within JavaScript. JSX provides a declarative way to define the structure and appearance of components in React.

JSX looks similar to HTML, but it is not valid HTML. It is a syntax extension that gets transformed into regular JavaScript function calls by tools like Babel. Here are some key points about JSX:

Without JSX

```javascript
const myElement = React.createElement('h1', {}, 'I do not use JSX!');

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(myElement);
```

### Difference between State and props

State - Manage data inside a component
Props - data received by components

### Ways to create React App

1. create-react-app
```javascript

npx create-react-app my-app
cd my-app
npm start

```
2. Vite - Faster and uses Rollup for module bundling

```javascript
npm create vite@latest

-- select framework 
-- select variant ( JS, TS )

```
3. Nx - known for monorepos, bundler to choose ( webpack, Vite ), choose CSS Preprocessor

```javascript
npx create-nx-workspace@latest
```
4. Next App

```javascript
npx create-next-app
```
5. Gatsby - Static Site Generation, Server Side Rendering - GraphQL

```javascript
npm init gatsby
```
### React tools

1. If you’re learning React or creating a new [single-page](https://legacy.reactjs.org/docs/glossary.html#single-page-application) app, use [Create React App](https://legacy.reactjs.org/docs/create-a-new-react-app.html#create-react-app).
1. If you’re building a server-rendered website with Node.js, try [Next.js](https://legacy.reactjs.org/docs/create-a-new-react-app.html#nextjs).
1. If you’re building a static content-oriented website, try [Gatsby](https://legacy.reactjs.org/docs/create-a-new-react-app.html#gatsby).
1. If you’re building a component library or integrating with an existing codebase, try

* [Neutrino](https://neutrinojs.org/) combines the power of [webpack](https://webpack.js.org/) with the simplicity of presets, and includes a preset for [React apps](https://neutrinojs.org/packages/react/) and [React components](https://neutrinojs.org/packages/react-components/).
* [Nx](https://nx.dev/react) is a toolkit for full-stack monorepo development, with built-in support for React, Next.js, [Express](https://expressjs.com/), and more.
* [Parcel](https://parceljs.org/) is a fast, zero configuration web application bundler that [works with React](https://parceljs.org/recipes/react/).
* [Razzle](https://github.com/jaredpalmer/razzle) is a server-rendering framework that doesn’t require any configuration, but offers more flexibility than Next.js.

### Creating a Toolchain from Scratch
A JavaScript build toolchain typically consists of:

1. A package manager, such as [Yarn](https://yarnpkg.com/) or [npm](https://www.npmjs.com/). It lets you take advantage of a vast ecosystem of third-party packages, and easily install or update them.
1. A bundler, such as [webpack](https://webpack.js.org/) or [Parcel](https://parceljs.org/). It lets you write modular code and bundle it together into small packages to optimize load time.
1. A compiler such as [Babel](https://babeljs.io/). It lets you write modern JavaScript code that still works in older browsers.
1. Hooks

### React Class Components

```jsx
import { Component } from 'react';

class Counter extends Component {
  state = {
    age: 42,
  };

  handleAgeChange = () => {
    this.setState({
      age: this.state.age + 1 
    });
  };

  render() {
    return (
      <>
        <button onClick={this.handleAgeChange}>
        Increment age
        </button>
        <p>You are {this.state.age}.</p>
      </>
    );
  }
}
```
* Class components are still supported by React, but they don’t recommend using them in new code.
* To define a React component as a class, extend the built-in Component class and define a render method. Only the render method is required, other methods are optional.
* this.context in class components is equivalent to useContext in function components.
* The props passed to a class component are available as this.props.
* Defining state in class components is equivalent to calling useState in function components.


### Class component Lifecycle Methods 

### Constructor()

**With and without constructor**
```jsx

class Counter extends Component {
  constructor(props) {
    super(props);
    this.state = { counter: 0 };
    this.handleClick = this.handleClick.bind(this);
  }

  handleClick() {
    // ...
  }



class Counter extends Component {
  state = { counter: 0 };

  handleClick = () => {
    // ...
  }


```
* The constructor runs before your class component mounts (gets added to the screen). 
* Typically, a constructor is only used for two purposes in React. It lets you declare state and bind your class methods to the class instance
* If you use modern JavaScript syntax, constructors are rarely needed. Instead, you can rewrite this code above using the public class field syntax which is supported both by modern browsers and tools like Babel
* Do not run any side effects or subscriptions in the constructor. Instead, use componentDidMount for that.
* constructor should not return anything.
* Inside a constructor, you need to call super(props) before any other statement. If you don’t do that, this.props will be undefined while the constructor runs, which can be confusing and cause bugs.
* Constructor is the only place where you can assign this.state directly. In all other methods, you need to use this.setState() instead. Do not call setState in the constructor.
* When you use server rendering, the constructor will run on the server too, followed by the render method. However, lifecycle methods like componentDidMount or componentWillUnmount will not run on the server.
* When Strict Mode is on, React will call constructor twice in development and then throw away one of the instances. This helps you notice the accidental side effects that need to be moved out of the constructor.

### componentDidCatch()

* If you define componentDidCatch, React will call it when some child component (including distant children) throws an error during rendering. This lets you log that error to an error reporting service in production.
* There is no direct equivalent for componentDidCatch in function components yet. If you’d like to avoid creating class components, write a single ErrorBoundary component.Alternatively, you can use the [react-error-boundary](https://github.com/bvaughn/react-error-boundary) package which does that for you.

### componentDidMount() 

* If you define the componentDidMount method, React will call it when your component is added (mounted) to the screen. This is a common place to start data fetching, set up subscriptions, or manipulate the DOM nodes.

If you implement componentDidMount, you usually need to implement other lifecycle methods to avoid bugs. For example, if componentDidMount reads some state or props, you also have to implement [componentDidUpdate](https://react.dev/reference/react/Component#componentdidupdate) to handle their changes, and [componentWillUnmount](https://react.dev/reference/react/Component#componentwillunmount) to clean up whatever componentDidMount was doing.


