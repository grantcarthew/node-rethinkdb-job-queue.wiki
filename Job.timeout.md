## Property Details

### Usage: Read Only

__Get:__ _Number_

*   Returns the `timeout` value configured for this job.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let timeout = savedJobs[0].timeout
  // timeout === 300000
}).catch((err) => {
  console.log(err)
})

```

## Description

For detail on what the `timeout` value is used for, see the [[Job Retry]] document.
