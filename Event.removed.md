## Event Details

### Subject: `Job`

### Signature: `(jobId)`

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has been removed from the queue.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('removed', (jobId) => {
  console.log('Job removed: ' + jobId)
})

```

## Description

The `removed` event is raised whenever a new job is removed from the queue.

See the [[Queue.removeJob]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
