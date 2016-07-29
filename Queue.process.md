## Method Signature

### `Queue.process(Function)`

__Parameter:__ `Function` - A job processing function supporting two parameters, `job` and `next`.

The `Function` signature is `function (job, next) { }`

__Returns:__ `Promise` => `true` - This `Promise` is from `Queue.ready()` ensuring the Queue is in a ready state.

__Example:__

```js

q.process((job, next) => {
  // Process the job here, call next when done
}

```