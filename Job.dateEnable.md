## Property Details

### Usage: Read Only

__Get:__ _Date_

*   Returns a JavaScript Date object representing when the job processing can be started.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  // savedJobs[0].dateEnable === The date the job processing can commence.
}).catch((err) => {
  console.log(err)
})

```

## Description

The `dateEnable` property of a job determines at what date and time the job is available for processing.

By default, if you do not change the `dateEnable` value it is set to the same value as the `dateCreated` property. By doing this the job is available for processing immediately.

If you change the `dateEnable` value on a job that has not been processed yet, or is queued for a retry, it will be delayed until the current time has moved past the value you assigned.

__Important:__ On a queue that is not busy it is possible for a custom `dateEnable` value to cause the job to be processed after the custom date and on the next [[master review process|Queue Master]]. Do not consider the date you assign to be the exact date and time the job will be processed.

For more detail and examples about the `dateEnable` property, see the [[Delayed Job]] document.