## Property Details

### Usage: Read / Write

__Default:__ Same as the [[Job.id]].

__Get:__ _String_

*   Returns the current [[name|Job Name]] for the job.

__Set:__ _String_

*   Sets the [[name|Job Name]] for the job. Consider using [[Job.setName]].

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob().setName('batman')
// Could use job.name = 'batman'

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let name = savedJobs[0].name
  // name === 'batman'
}).catch(err => console.error(err))

```

## Description

For detail on `Job.name` values, see the [[Job Name]] document.
