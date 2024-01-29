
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
**React**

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

### JSX

1. JSX stands for JavaScript XML.
1. JSX allows us to write HTML in React.
1. JSX makes it easier to write and add HTML in React.
1. JSX allows us to write HTML elements in JavaScript and place them in the DOM without any createElement() and/or appendChild() methods.
1. JSX converts HTML tags into react elements.

Without JSX

```javascript
const myElement = React.createElement('h1', {}, 'I do not use JSX!');

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(myElement);
```