## Method Signature

### `Job.addLog(log)`

__Parameter:__ `log` _Object_

*   A `log` object created by calling [[Job.createLog]].

__Returns:__ `Promise` => `Number`

*   The number represents the number of log entries updated.

## Description

During the life cycle of a job the Queue objects will populate job history as log entries. These log entries are stored on the `Job.log` property. At anytime you can call [[Queue.getJob]] and examine the logs.

For any reason at all you may want to add your own log entry to a job in the queue. This is easy to do thanks to both the [[Job.createLog]] and the [[Job.addLog]] methods on a Job object. Once a log has been added to the job it will exist in the database on the `Job.log` property within an Array of log entries.

Here is what a job with log history looks like.





 


After calling `job.createLog()` and getting a `log` object, save it against the job in the database using `job.addLog(log)`.

