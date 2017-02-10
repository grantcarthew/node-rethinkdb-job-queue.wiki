## Property Details

### Usage: Read / Write

__Get:__ _Number_

*   Returns the `retryMax` value configured for this job.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let retryMax = savedJobs[0].retryMax
  // retryMax === 3
}).catch(err => console.error(err))

```

## Description

For detail on what the `retryMax` value is used for, see the [[Job Retry]] document.
