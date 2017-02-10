## Property Details

### Usage: Read / Write

__Get:__ _String_

*   Returns the current [[status|Job Status]] for the job.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let status = savedJobs[0].status
  // status === 'waiting'
}).catch(err => console.error(err))

```

## Description

For detail on `Job.status` values, see the [[Job Status]] document.
