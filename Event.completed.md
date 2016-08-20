## Event Details

### Subject: `Job`

### Signature: `(jobId)`

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has finished being processed successfully.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('completed', (jobId) => {
  console.log('Job completed: ' + jobId)
})

```

## Description

The `completed` event is raised whenever a job has finished being processed successfully.

See the [[Queue.process]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
