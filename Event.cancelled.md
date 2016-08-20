## Event Details

### Subject: `Job`

### Signature: `(jobId)`

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has been cancelled.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('cancelled', (jobId) => {
  console.log('Job cancelled: ' + jobId)
})

```

## Description

The `cancelled` event is raised whenever a job is cancelled.

See the [[Queue.cancelJob]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
