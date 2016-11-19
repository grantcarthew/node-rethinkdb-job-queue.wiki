## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that started processing the job.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that is currently being processed.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('processing', (queueId, jobId) => {
  console.log('Job being processed: ' + jobId)
})

```

## Description

The `processing` event is raised whenever a job is starting to be processed.

See the [[Queue.process]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
