## Method Signature

### `Job.setTimeout(timeout)`

__Parameter:__ `timeout` _Number_

*   The new `timeout` value for the job in milliseconds.

__Returns:__ `Job Object`

__Example:__

```js

job.setTimeout(10000)

// or

q.createJob().setTimeout(10000)

```

## Description

The `Job.setTimeout` method changes the current `timeout` value assigned to the job. This change is not persisted to the database. Use [[Queue.addJob]] or [[Job.update]] to save any changes.

See the [[Job Options]] document for more detail.

