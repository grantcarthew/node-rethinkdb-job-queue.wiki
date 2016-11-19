## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId, percent)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that updated the progress.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has been added to the queue.

__Returns:__ `percent` _Number_

*   The reported percentage completed for the job.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('progress', (queueId, jobId, percent) => {
  console.log('Job still being processed: ' + jobId)
  console.log('Job progress: ' + percent)
})

```

## Description

The `progress` event is raised whenever a job handling function updates the progress of the job.

See the [[Job.updateProgress]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
