## Property Details

### Usage: Read Only

__Get:__ _Number_

*   The current reported progress of the job in percentage.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let pc = savedJobs[0].progress
  // pc === 0
}).catch((err) => {
  console.log(err)
})

```

## Description

The job progress is updated by the job handler function passed to [[Queue.process]] and hence is in the consumers control.
For detail on how `progress` works, see the [[Job.setProgress]] document.