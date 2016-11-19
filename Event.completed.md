## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId, isRepeating)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that completed processing the job.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has finished being processed successfully.

__Returns:__ `isRepeating` _Boolean_

*   A flag to indicate the repeating status of the job.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('completed', (queueId, jobId, isRepeating) => {
  console.log('Processing Queue: ' + queueId)
  console.log('Job completed: ' + jobId)
  console.log('Is job repeating: ' + isRepeating)
})

```

## Description

The `completed` event is raised whenever a job has finished being processed successfully.

See the [[Queue.process]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
