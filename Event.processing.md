## Event Details

### Subject: `Job`

### Signature: `(jobId)`

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that is currently being processed.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('processing', (jobId) => {
  console.log('Job being processed: ' + jobId)
})

```

## Description

The `processing` event is raised whenever a job is starting to be processed.

See the [[Queue.process]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
