## Method Signature

### `Queue.pause()`

__Returns:__ `Promise` => `true`

*   Will only ever resolve to `true`.

__Example:__

```js

q.pause().then(() => {
  // The Queue object is now paused
}).catch((err) => {
  console.error(err)
})

```

## Description

The `Queue.pause` method is for pausing the local Queue object. There is no global queue pause. After calling `Queue.pause` your code will wait until all running jobs have finished before resolving the Promise.

If you are wanting to stop the queue gracefully, try [[Queue.stop]] instead of `Queue.pause`.
