## Property Details

### Usage: Read Only

__Get:__ _Number_

*   Returns the current `retryCount` or number of retries the job has had.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let retryCount = savedJobs[0].retryCount
  // retryCount === 0
}).catch((err) => {
  console.log(err)
})

```

## Description

For detail on what the `retryCount` value is used for, see the [[Job Retry]] document.