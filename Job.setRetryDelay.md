## Method Signature

### `Job.setRetryDelay(retryDelay)`

__Parameter:__ `retryDelay` _Number_

*   The new `retryDelay` value for the job in milliseconds.

__Returns:__ `Job Object`

__Example:__

```js

job.setRetryDelay(6000000)

// or

q.createJob().setRetryDelay(6000000)

```

## Description

The `Job.setRetryDelay` changes the current `retryDelay` value assigned to the job. This change is not persisted to the database. Use [[Queue.addJob]] or [[Job.update]] to save any changes.

See the [[Job Options]] document for more detail.

