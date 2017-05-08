## Method Signature

### `Job.setRepeatDelay(repeatDelay)`

__Parameter:__ `repeatDelay` _Number_

*   The new `repeatDelay` value time period in milliseconds.

__Returns:__ `Job Object`

__Example:__

```js

job.setRepeatDelay(12000)

// or

q.createJob().setRepeatDelay(12000)

```

## Description

The `Job.setRepeatDelay` method changes the current `repeatDelay` value assigned to the job. This change is not persisted to the database. Use [[Queue.addJob]] or [[Job.update]] to save any changes.

See the [[Job Repeat]] document for more detail.

