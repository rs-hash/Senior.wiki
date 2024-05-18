## Sum of integers from 1 to 10

```jsx
function sumOfNumbersMath(n) {
    return Math.floor((n * (n + 1)) / 2);
}

function sumOfNumbersSpreadReduce(n) {
    return [...Array(n).keys()].reduce((acc, val) => acc + val + 1, 0);
}
```