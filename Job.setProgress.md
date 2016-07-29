## Method Signature

### `Job.setProgress(Number)`

__Parameter:__ `Number` - An integer between 0 and 100 representing percentage processed.

__Returns:__ `Promise` => `true`

__Example:__

```js

job.setProgress(30).catch((err) => {
  console.error(err)
})

```