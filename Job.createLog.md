## Method Signature

### `Job.createLog(message[, type, status])`

__Parameter:__ `message`

*   A string message added to the `log.message` property.

__Parameter:__ `type` _OPTIONAL_

*   The type of log message being either `information`, `warning`, or `error`.
*   Default: `information`

__Parameter:__ `status` _OPTIONAL_

*   The [[job status|Job Status]] for the log entry.
*   Default: The jobs current status.

__Returns:__ `Object`

*   Customize the log entry then [[Job.addLog]].

__Example:__

```js

let logEntry = job.createLog('Job priority change')

```

## Description

During the life cycle of a Job object, log entries are added to the job by the Queue object. These log entries are useful for seeing the history of a job.

As a convenience you can use `Job.createLog` to get a basic log schema populated with the jobs main properties. The returned `log` object will not be saved into the database until [[Job.addLog]] is called passing in the `log` object.

Once you have the `log` object, populate it with any values you would like to record for future reference prior to calling [[Job.addLog]].
