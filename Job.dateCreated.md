## Property Details

### Usage: Read Only

__Get:__ _Date_

*   Returns a JavaScript Date object representing when the job was created.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  // savedJobs[0].dateCreated === The date the job was created
}).catch((err) => {
  console.log(err)
})

```

## Description

When jobs are retrieved from the queue database table, if they all have the same [[priority|Job Options]] they are ordered by `Job.dateCreated`.

Apart from that the `Job.dateCreated` value is handy for logging, debugging, or reporting.