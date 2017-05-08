## Method Signature

### `Job.setRetryMax(retryMax)`

__Parameter:__ `retryMax` _Number_

*   The new `retryMax` value for the job representing how many times the job will be retried.

__Returns:__ `Job Object`

__Example:__

```js

job.setRetryMax(6)

// or

q.createJob().setRetryMax(6)

```

## Description

The `Job.setRetryMax` changes the current `retryMax` value assigned to the job. This change is not persisted to the database. Use [[Queue.addJob]] or [[Job.update]] to save any changes.

See the [[Job Options]] document for more detail.

