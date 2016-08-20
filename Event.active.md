## Event Details

### Subject: `Job`

### Signature: `(jobId)`

*   Returns the [[Job.id]] for the job that is starting to be processed.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('active', (jobId) => {
  console.log('Job being processed:' + jobId)
})

```

## Description

The `active` event is raised whenever a new job is starting to be processed by the queue.

See the [[Queue.process]] method and the `changeFeed` [[queue option|Queue Options]] for more detail.
