## Property Details

### Usage: Read Only

__Get:__ _Boolean_

*   Returns `true` or `false` depending on if the Queue object is [[paused|Queue.pause]] or not.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let paused = q.paused()
// paused === false

q.pause().then(() => {
  paused = q.paused
  // paused === true
}).catch((err) => {
  console.error(err)
})

```

## Description

See [[Queue.pause]] and [[Queue.resume]] documents for more detail.