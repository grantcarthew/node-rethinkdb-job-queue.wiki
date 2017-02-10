## Property Details

### Usage: Read / Write

__Get:__ _Number_

*   Returns the `repeatDelay` value configured for this job.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let repeatDelay = savedJobs[0].repeatDelay
  // repeatDelay === 300000
}).catch(err => console.error(err))

```

## Description

See the [[Job Repeat]] document for more detail.
