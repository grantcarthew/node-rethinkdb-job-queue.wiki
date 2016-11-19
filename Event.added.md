## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that added the job.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has been added to the queue.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('added', (queueId, jobId) => {
  console.log('Job added:' + jobId)
})

```

## Description

The `added` event is raised whenever a new job is added to the queue.

See the [[Queue.addJob]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
