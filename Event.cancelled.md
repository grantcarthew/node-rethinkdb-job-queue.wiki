## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that cancelled the job.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has been cancelled.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('cancelled', (queueId, jobId) => {
  console.log('Job cancelled: ' + jobId)
})

```

## Description

The `cancelled` event is raised whenever a job is cancelled.

See the [[Queue.cancelJob]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
