## Method Signature

### `Job.setRepeat(repeat)`

__Parameter:__ `repeat` _Boolean or Number_

*   The new `repeat` value to process jobs more than once.

__Returns:__ `Job Object`

__Example:__

```js

job.setRepeat(6)

// or

q.createJob().setRepeat(6)

```

## Description

The `Job.setRepeat` method changes the current `repeat` value assigned to the job. This change is not persisted to the database. Use [[Queue.addJob]] or [[Job.update]] to save any changes.

See the [[Job Repeat]] document for more detail.

