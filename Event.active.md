## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that activated the job.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that is ready to be processed.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('active', (queueId, jobId) => {
  console.log('Job ready to be processed:' + jobId)
})

```

## Description

The `active` event is raised whenever a job is retrieved from the queue database table and is ready to be processed.

See the [[Queue.process]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
