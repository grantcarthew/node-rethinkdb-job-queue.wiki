## Method Signature

### `Job.addLog(data, message, type, status)`

__Parameter:__ `data` _Object Optional_

*   Data that will be added to the `log.data` property.
*   __Default:__ An empty object.

__Parameter:__ `message` _String Optional_

*   String that will be added to the `log.message` property.
*   __Default:__ 'See the data attached to this log entry'

__Parameter:__ `type` _String Optional_

*   String that will be added to the `log.type` property. Typically `information`, `warning`, or `error`.
*   __Default:__ `information`

__Parameter:__ `status` _String Optional_

*   String that will be added to the `log.status` property.
*   __Default:__ The job current status.

__Returns:__ `Promise` => `true`

__Example:__

```js

job.addLog({ foo: 'bar' }).catch(err => console.error(err))

```

## Description

During the life cycle of a job the Queue objects will populate job history as log entries. At anytime you can call [[Queue.getJob]] or [[Queue.findJob]] and examine the `Job.log` property.

For any reason at all you may want to add your own log entry to a job in the queue. This is easy to do thanks to the `Job.addLog` method on a Job object. Once a log has been added to the job it will exist in the database on the `Job.log` property within an Array of log entries.

So you can appreciate what a job log looks like, here is the result of calling `Job.getCleanCopy(true)` on a job with some history. This job was taken from the `rethinkdb-job-queue` process [[tests|Testing]].

```js

{
  "dateCreated": Sun Oct 09 2016 22:57:18 GMT+00:00 ,
  "dateEnable": Sun Oct 09 2016 22:57:36 GMT+00:00 ,
  "dateFinished": Sun Oct 09 2016 22:57:30 GMT+00:00 ,
  "dateStarted": Sun Oct 09 2016 22:57:29 GMT+00:00 ,
  "id":  "c8536c2a-4fc9-42d0-9ee0-3b8f6a876ed4" ,
  "log": [
    {
      "data": null ,
      "date": Sun Oct 09 2016 22:57:18 GMT+00:00 ,
      "message":  "Job added to the queue" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 0 ,
      "status":  "waiting" ,
      "type":  "information"
    } ,
    {
      "date": Sun Oct 09 2016 22:57:18 GMT+00:00 ,
      "message":  "Job retrieved and active" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 0 ,
      "status":  "active" ,
      "type":  "information"
    } ,
    {
      "data": {
        "message":  "Job timed out (run time > 1000 sec)" ,
        "name":  "Error" ,
        "stack":  "Error: Job timed out (run time > 1000 sec)
            at Timeout.timeoutHandler (/home/grant/node-rethinkdb-job-queue/src/queue-process.js:113:17)
            at tryOnTimeout (timers.js:232:11)
            at Timer.listOnTimeout (timers.js:202:5)"
    } ,
      "date": Sun Oct 09 2016 22:57:19 GMT+00:00 ,
      "duration": 1027 ,
      "errorMessage":  "Job timed out (run time > 1000 sec)" ,
      "errorStack":  "Error: Job timed out (run time > 1000 sec)
          at Timeout.timeoutHandler (/home/grant/node-rethinkdb-job-queue/src/queue-process.js:113:17)
          at tryOnTimeout (timers.js:232:11)
          at Timer.listOnTimeout (timers.js:202:5)" ,
      "message":  "Job processing failed" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 1 ,
      "status":  "failed" ,
      "type":  "warning"
    } ,
    {
      "date": Sun Oct 09 2016 22:57:20 GMT+00:00 ,
      "message":  "Job retrieved and active" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 1 ,
      "status":  "active" ,
      "type":  "information"
    } ,
    {
      "data": {
        "message":  "Job timed out (run time > 1000 sec)" ,
        "name":  "Error" ,
        "stack":  "Error: Job timed out (run time > 1000 sec)
            at Timeout.timeoutHandler (/home/grant/node-rethinkdb-job-queue/src/queue-process.js:113:17)
            at tryOnTimeout (timers.js:232:11)
            at Timer.listOnTimeout (timers.js:202:5)"
    } ,
      "date": Sun Oct 09 2016 22:57:21 GMT+00:00 ,
      "duration": 1036 ,
      "errorMessage":  "Job timed out (run time > 1000 sec)" ,
      "errorStack":  "Error: Job timed out (run time > 1000 sec)
          at Timeout.timeoutHandler (/home/grant/node-rethinkdb-job-queue/src/queue-process.js:113:17)
          at tryOnTimeout (timers.js:232:11)
          at Timer.listOnTimeout (timers.js:202:5)" ,
      "message":  "Job processing failed" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 2 ,
      "status":  "failed" ,
      "type":  "warning"
    } ,
    {
      "date": Sun Oct 09 2016 22:57:24 GMT+00:00 ,
      "message":  "Job retrieved and active" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 2 ,
      "status":  "active" ,
      "type":  "information"
    } ,
    {
      "data": {
        "message":  "Job timed out (run time > 1000 sec)" ,
        "name":  "Error" ,
        "stack":  "Error: Job timed out (run time > 1000 sec)
            at Timeout.timeoutHandler (/home/grant/node-rethinkdb-job-queue/src/queue-process.js:113:17)
            at tryOnTimeout (timers.js:232:11)
            at Timer.listOnTimeout (timers.js:202:5)"
    } ,
      "date": Sun Oct 09 2016 22:57:25 GMT+00:00 ,
      "duration": 1074 ,
      "errorMessage":  "Job timed out (run time > 1000 sec)" ,
      "errorStack":  "Error: Job timed out (run time > 1000 sec)
          at Timeout.timeoutHandler (/home/grant/node-rethinkdb-job-queue/src/queue-process.js:113:17)
          at tryOnTimeout (timers.js:232:11)
          at Timer.listOnTimeout (timers.js:202:5)" ,
      "message":  "Job processing failed" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 3 ,
      "status":  "failed" ,
      "type":  "warning"
    } ,
    {
      "date": Sun Oct 09 2016 22:57:29 GMT+00:00 ,
      "message":  "Job retrieved and active" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 3 ,
      "status":  "active" ,
      "type":  "information"
    } ,
    {
      "data": {
        "message":  "Job timed out (run time > 1000 sec)" ,
        "name":  "Error" ,
        "stack":  "Error: Job timed out (run time > 1000 sec)
            at Timeout.timeoutHandler (/home/grant/node-rethinkdb-job-queue/src/queue-process.js:113:17)
            at tryOnTimeout (timers.js:232:11)
            at Timer.listOnTimeout (timers.js:202:5)"
    } ,
      "date": Sun Oct 09 2016 22:57:30 GMT+00:00 ,
      "duration": 1030 ,
      "errorMessage":  "Job timed out (run time > 1000 sec)" ,
      "errorStack":  "Error: Job timed out (run time > 1000 sec)
          at Timeout.timeoutHandler (/home/grant/node-rethinkdb-job-queue/src/queue-process.js:113:17)
          at tryOnTimeout (timers.js:232:11)
          at Timer.listOnTimeout (timers.js:202:5)" ,
      "message":  "Job processing failed" ,
      "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
      "retryCount": 3 ,
      "status":  "terminated" ,
      "type":  "error"
    }
  ] ,
  "priority": 40 ,
  "progress": 0 ,
  "queueId":  "WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:1460:d464d60d-1fff-48ce-9a64-3a988b4a3f6b" ,
  "retryCount": 3 ,
  "retryDelay": 2000 ,
  "retryMax": 3 ,
  "status":  "terminated" ,
  "timeout": 1000
}

```

## Should I add a `Log`, `string`, or `data`?

#### `Log` Object

The preferred method for adding a complex log entry to a job would be to first call [[Job.createLog]] to obtain a `Log` object, populate the object with extra information, then commit the log to the database by calling `Job.addLog`.

```js

let log = job.createLog() // createLog has some parameters not shown here
log.message = 'This is your log message'
// Add any other properties you want to the log
log.jobState = { // Some complex object }

job.addLog(log).catch(err => console.log(err))

```

#### `String` Message

If you only need to log a quick message against the job, simply call `Job.addLog` passing in a message string. The message will be attached to the `log.message` property of the log entry.

```js

job.addLog('This is your log message').catch(err => console.log(err))

```

#### `Data` Object

Finally, you can add a complex object by passing it to the `addLog` method. The object will be attached to the `log.data` property of the log entry.

```js

job.addLog({ // Some complex object }).catch(err => console.log(err))

```

## Example

The following is a complete example of creating a job, adding it to the queue, creating a log, adding the log to the job, and getting the job from the database. This example does not include processing jobs with [[Queue.process]].

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob({ content: 'some job data' })

q.addJob(job).then((savedJobs) => {
  sJob = savedJobs[0]

  const newLog = sJob.createLog('log history message')
  newLog.extraInformation = 'Something you want to add'

  return sJob.addLog(newLog)
}).then(() => {
  // The in memory job will have the new log
  // No need to call getJob
  return q.getJob(job)
}).then((ourJobs) => {
  oJob = ourJobs[0]

  // oJob.log.length === 2
  // One log for being added to the queue and
  // one custom log entry.

  // oJob.log[1].extraInformation === 'Something you want to add'

}).catch(err => console.error(err))

```
