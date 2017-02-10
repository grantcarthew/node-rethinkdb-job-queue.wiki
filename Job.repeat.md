## Property Details

### Usage: Read / Write

__Get:__ _Boolean or Number_

*   Returns the `repeat` value configured for this job.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let repeat = savedJobs[0].repeat
  // repeat === false
}).catch(err => console.error(err))

```

## Description

See the [[Job Repeat]] document for more detail.
