## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that terminated the job.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has failed processing and has no retries available.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('terminated', (queueId, jobId) => {
  console.log('Job terminated: ' + jobId)
})

```

## Description

The `terminated` event is raised whenever a job has failed processing and has no retries available. If the job has retries available, the [[failed|Event.failed]] event is raised.

See the [[Queue.process]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
