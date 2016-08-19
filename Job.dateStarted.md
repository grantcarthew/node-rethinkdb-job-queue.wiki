## Property Details

### Usage: Read Only

__Get:__ _Date_

*   Returns a JavaScript Date object representing when the job processing started.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  // savedJobs[0].dateStarted === The date the job processing started
}).catch((err) => {
  console.log(err)
})

```

## Description

During the life cycle of a job the `Job.dateStarted` property may get updated several times. See the [[Job Retry]] document for an explanation of the job activation and failure process. Each time job processing is initiated the `Job.dateStarted` value gets updated.

Within the Queue object, `Job.dateStarted` is used to calculate job processing duration for logging.