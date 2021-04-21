The extension under the hood uses the [node's API](https://nodejs.org/api/perf_hooks.html#perf_hooks_performance_measurement_apis) and adds marks before and after the expressions that users would like to evaluate their performance.

By using the `//?` chars after an expression, the extension prints the execution time of this expression in milliseconds.

### Example

```js
function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

(async function() {
  await delay(1000); //?
})()
```

Users can create a performance mark by using the `//?=markName`. They can choose whatever name they want for their mark name. After they create a mark they can measure the performance from this expression until one other by referencing the start mark's name like the examples below.

```js
function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

(async function() {
  let beforeDelay; //?=myFirstMark
  await delay(1000); //?myFirstMark
})()

setTimeout(() => {
  const oneExpression = 1; //?=markName
  setTimeout(() => {
    const otherExpression = 1; //?markName
    setTimeout(() => {
      const oneOtherExpression = 1; //?markName
    }, 1000);
  }, 1000);
}, 1000);
```