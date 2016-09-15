## Property Details

### Usage: Read Only

__Get:__ _Date_

*   Returns a JavaScript Date object representing when the job processing failed or completed.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  // savedJobs[0].dateFinished === The date the job processing failed or completed
}).catch((err) => {
  console.log(err)
})

```

## Description

The `Job.dateFinished` value can be updated when one of the following occurs.

*   The job completes successfully.
*   The job fails with [[job retries|Job Retry]] available.
*   The job fails with no [[job retries|Job Retry]] or no more [[job retries|Job Retry]].

Once a job is done and dusted its [[status|Job Status]] in the queue database table will be either `completed`, `cancelled`, or `terminated`. A job in this state is considered to be finished.

Depending on the `removeFinishedJobs` [[Queue Master]] option, the `Job.dateFinished` value is used to determine if the job should be removed from the database. Specifically if `removeFinishedJobs` is set to a `Number` and not disabled.

See the [[Queue Options]] and [[Queue Master]] documents for more detail.
