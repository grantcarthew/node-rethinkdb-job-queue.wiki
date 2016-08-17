## Method Signature

### `Job.getCleanCopy()`

__Parameter:__ None.

__Returns:__ A JavaScript Object populated with the properties of the job.

__Example:__

```js

let jobData = job.getCleanCopy()

```

This method is mostly used within the `rethinkdb-job-queue` to save the jobs to the database. You can use this method if you want a copy of the job properties.

The returned job object has all methods and the reference to the owning Queue removed leaving only the jobs properties. The `Job.priority` value will be converted to an integer rather than the string used within your code.

```js
const Queue = require('rethinkdb-job-queue')
const queue = new Queue(options)

const job = queue.createJob({ job:data })
const cleanCopy = job.cleanCopy
```
