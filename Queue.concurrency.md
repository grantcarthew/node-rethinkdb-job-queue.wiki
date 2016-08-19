## Property Details

### Usage: Read Write

__Set:__ _Number_

*   The new `concurrency` value you want for the Queue object.

__Get:__ _Number_

*   Find out the currently configured `concurrency` value.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let concurrency = q.concurrency
// concurrency === 1

q.concurrency = 500
concurrency = q.concurrency
// concurrency === 500

```

## Description

The `Queue.concurrency` property is very flexible.

If you set the concurrency for the Queue object to be 100, the Queue object will start processing 100 jobs maximum. If you then adjust the concurrency value to 10, as the jobs finish off the [[Queue.running]] property will report a falling number of jobs being processed until it hits 10.

You can change the concurrency at any time to any positive value.

__Warning:__ If your jobs will block the Node.js process, consider scaling out your queue to multiple Node.js processes.

See the [[Queue Options]] document for more detail.