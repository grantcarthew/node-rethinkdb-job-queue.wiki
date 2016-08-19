## Property Details

### Usage: Read Only

__Get:__ _String_

*   Returns one of the available [[job priority|Job-Options#job-priority-option]] value.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let priority = savedJobs[0].priority
  // priority === 'normal'
}).catch((err) => {
  console.log(err)
})

```

## Description

For detail on what the `priority` values mean, see the [[Job Options|Job-Options#job-priority-option]] document.