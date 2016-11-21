## Event Details

### Subject: `Job`

### Signature: `(jobId)`

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has been reanimated.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('reanimated', (queueId, jobId) => {
  console.log('Job reanimated by: ' + queueId)
  console.log('Job reanimated: ' + jobId)
})

```

## Description

The `reanimated` event is raised whenever a job has been reanimated.

See the [[Queue.reanimateJob]] method for more detail.
