## useMemo

useMemo is a React Hook that lets you cache the result of a calculation between re-renders.

need to pass two things to useMemo:
* A calculation function that takes no arguments, like () =>, and returns what you wanted to calculate.
* A list of dependencies including every value within your component that’s used inside your calculation.

`when to use`
* If a calculation takes more than 1ms, makes sense to memo that value
* useMemo won’t make the first render faster. It only helps you skip unnecessary work on updates. - CPU throttling to check if it works

`Optimizing with useMemo is only valuable in a few cases:`

* The calculation you’re putting in useMemo is noticeably slow, and its dependencies rarely change.
* You pass it as a prop to a component wrapped in [memo.](https://react.dev/reference/react/memo) You want to skip re-rendering if the value hasn’t changed. Memoization lets your component re-render only when dependencies aren’t the same.
* The value you’re passing is later used as a dependency of some Hook. For example, maybe another useMemo calculation value depends on it. Or maybe you are depending on this value from [useEffect.](https://react.dev/reference/react/useEffect)

`In practice, you can make a lot of memoization unnecessary by following a few principles:`
* When a component visually wraps other components, let it [accept JSX as children.](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children) This way, when the wrapper component updates its own state, React knows that its children don’t need to re-render.
* Prefer local state and don’t [lift state up](https://react.dev/learn/sharing-state-between-components) any further than necessary. F
* Keep your [rendering logic pure.](https://react.dev/learn/keeping-components-pure)
* Avoid [unnecessary Effects that update state.](https://react.dev/learn/you-might-not-need-an-effect)
* Try to [remove unnecessary dependencies from your Effects](https://react.dev/learn/removing-effect-dependencies)