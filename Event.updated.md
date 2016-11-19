## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that updated the job details.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has been updated in the queue.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('updated', (queueId, jobId) => {
  console.log('Job updated:' + jobId)
})

```

## Description

The `updated` event is raised whenever a job in the queue is changed by using the [[Job.update]] method.

See the [[Job.update]] and [[Job Editing]] documents for more detail.
