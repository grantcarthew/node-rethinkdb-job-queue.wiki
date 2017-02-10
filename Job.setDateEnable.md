## Method Signature

### `Job.setDateEnable(dateEnable)`

__Parameter:__ `dateEnable` _Date_

*   The new `dateEnable` value for the job.

__Returns:__ `Promise` => `Job Object`

__Example:__

```js

job.setDateEnable(new Date())

// or

q.createJob().setDateEnable(new Date())

```

## Description

The `Job.setDateEnable` changes the current `dateEnable` value assigned to the job.

See the [[Job Options]] and the [[Delayed Job]] documents for more detail.

