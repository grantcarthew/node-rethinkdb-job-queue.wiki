## Event Details

### Subject: `Job`

### Signature: `(queueId, jobId)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that added the job log entry.

__Returns:__ `jobId` _String_

*   The [[Job.id]] for the job that has had a log entry added.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('log', (queueId, jobId) => {
  console.log('Job log entry added: ' + jobId)
})

```

## Description

The `log` event is raised whenever a job has a custom log entry added to the job. It is not raised on the standard queue logging process. For example; if a job fails, a log entry is added to the job with details about the failure. This will not raise the `log` event. Only custom log entries will raise the `log` event.

See the [[Job.addLog]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
