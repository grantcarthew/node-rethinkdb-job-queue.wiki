## Method Signature

### `Job.createLog(message, _type_, _status_)

__Parameter:__ `message` - A string message added to the `log.message` property.

__Parameter:__ `type` - _OPTIONAL_ The type of log message being `information`, `warning`, or `error`. 

__Parameter:__ `status` - _OPTIONAL_ The job status for the log entry. See [[Job Status]].

__Returns:__ `Object` - Use to add more log information if desired.

__Example:__

```js

let logEntry = job.createLog('Job priority change')

```

## Description

Use `createLog` to get a basic schema populated with the jobs main properties. The returned `log` object will not be saved into the database until `job.addLog()` is called passing in the `log` object.

Once you have the `log` object, populate it with any values you would like to record for future reference prior to calling `job.addLog()`.
