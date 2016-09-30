## Method Signature

### `Job.setPriority(priority)`

__Parameter:__ `prioirty` _String_

*   A valid string `priority` value.
*   Supported priorities: 'lowest', 'low', 'normal', 'medium', 'high', 'highest'

__Returns:__ `Job Object`

__Example:__

```js

job.setPriority('high')

// or

q.createJob().setPriority('high')

```

## Description

The `Job.setPriority` method changes the current `priority` value assigned to the job.

See the [[Job Options]] document for more detail.

