## Event Details

### Subject: `Queue`

### Signature: `()`

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('idle', () => {
  console.log('Queue is idle')
})

```

## Description

The `idle` event is raised when the Queue object is not processing any jobs. The Queue object is idle when the [[Queue.running]] property is returning the number zero. This is a local Queue object event only.

See the [[Queue.idle]] property for more detail.