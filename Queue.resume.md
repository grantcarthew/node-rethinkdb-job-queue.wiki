## Method Signature

### `Queue.resume()`

__Returns:__ `Promise` => `true`

*   Will only ever resolve to `true`.

__Example:__

```js

q.resume().then(() => {
  // The queue will now be running.
}).catch((err) => {
  console.error(err)
})

```

## Description

There is only one time you should call `Queue.resume` and that is after calling [[Queue.pause]]. There is nothing wrong with pausing and resuming the Queue object.

_Warning:_ You can not resume a [[stopped|Queue.stop]] Queue object. If you have a stopped Queue object, remove any reference to it and create a new Queue object.
