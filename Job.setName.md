## Method Signature

### `Job.setName(name)`

__Parameter:__ `name` _String_

*   The new job `name` value.

__Returns:__ `Job Object`

__Example:__

```js

job.setName('Unique Job Name or Group Name')

// or

q.createJob().setName('Unique Job Name or Group Name')

```

## Description

The `Job.setName` method changes the current `name` value assigned to the job. This change is not persisted to the database. Use [[Queue.addJob]] or [[Job.update]] to save any changes.

See the [[Job Name]] document for more detail.

