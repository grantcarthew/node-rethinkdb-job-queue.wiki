## Description

For any number of reasons you may need to cancel a job currently in the queue. There are two ways you can do this; using [[Queue.cancelJob]], or by calling [next()](https://github.com/grantcarthew/node-rethinkdb-job-queue/wiki/Queue.process#nextjobresult) passing a customized `Error` object.

This document explains the differences and when to use them.

## `Queue.cancelJob`

The `Queue.cancelJob` method can be called while a job is in the queue with a `waiting`, `failed`, or `active` status. By calling the [[Queue.cancelJob]] method you will cause the job to change status to `cancelled` which will permanently prevent the job from being picked up for processing.

_Note: You can reanimate jobs. See the [[Job Editing]] document for more detail._

If you are using `rethinkdb-job-queue` in a distributed environment and you have the [change feed](https://github.com/grantcarthew/node-rethinkdb-job-queue/wiki/Queue-Options#queue-changefeed-option) option enabled for your worker Queue objects, calling `Queue.cancelJob` will be received by all Queue objects. If you cancel the job from a Queue object that is not processing the job, and the job is being processed by another Queue object, a [[Queue.process]] callback called `onCancel` will be invoked. This will allow the Queue object processing the job to gracefully stop the processing of the job.

## Examples

This example shows cancelling a job in the queue using `Queue.cancelJob`.

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

let job = q.createJob()

q.addJob(job).catch((err) => {
  console.error(err)
})

q.process((job, next, onCancel) => {
  // Process your job here.
  onCancel(job, () => {
    // Gracefully stop your job here.
  })
})

// Elsewhere in your code, cancel jobs.
// This can be on another process or host as long
// as the changeFeed option is enabled.
q.cancelJob(job).catch(err => console.error(err))

```

