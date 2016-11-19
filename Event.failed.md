## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that failed the job.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has failed processing.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('failed', (queueId, jobId) => {
  console.log('Job failed: ' + jobId)
})

```

## Description

The `failed` event is raised whenever a job has failed processing and has retries available. If the job has no retries, the [[terminated|Event.terminated]] event is raised.

See the [[Queue.process]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
