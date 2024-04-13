## useContext
useContext is a React Hook that lets you read and subscribe to [context](https://react.dev/learn/passing-data-deeply-with-context) from your component.

```jsx
import { useContext } from 'react';

function MyComponent() {
  const theme = useContext(ThemeContext);
  // ...
```

### Parameters 
SomeContext: The context that you’ve previously created with [createContext](https://react.dev/reference/react/createContext). The context itself does not hold the information, it only represents the kind of information you can provide or read from components.

### Returns 
useContext returns the context value for the calling component. It is determined as the value passed to the closest `SomeContext.Provider` above the calling component in the tree. If there is no such provider, then the returned value will be the defaultValue you have passed to [createContext](https://react.dev/reference/react/createContext) for that context. The returned value is always up-to-date. React automatically re-renders components that read some context if it changes.

### Caveats
* useContext() always looks for the closest provider above the component that calls it. It searches upwards and does not consider providers in the component from which you’re calling useContext().

### Code Example

```jsx
import { useState, createContext, useContext } from "react";
import Form from "./Form";

const ThemeContext = createContext(null);
export const useThemeContext = () => useContext(ThemeContext);

const Parent = () => {
  const [theme, setTheme] = useState("dark");

  return (
    <ThemeContext.Provider value={theme}>
      <h2>Welcome to theme example</h2>
      <Form />
      <input
        type="checkbox"
        checked={theme === "dark"}
        onChange={(e) => {
          setTheme(e.target.checked ? "dark" : "light");
        }}
      />
    </ThemeContext.Provider>
  );
};

export default Parent;


// Form

import { useThemeContext } from "./Example3";

const Form = () => {
  const currentTheme = useThemeContext();
  return (
    <>
      <div
        style={
          currentTheme === "dark"
            ? { backgroundColor: "black" }
            : { backgroundColor: "white" }
        }
      >
        <h2
          style={
            currentTheme === "dark" ? { color: "white" } : { color: "black" }
          }
        >
          Form{" "}
        </h2>
      </div>
    </>
  );
};

export default Form;

```