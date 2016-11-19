## Event Details

### Subject: `Queue`

### Signature: `(queueId, global)`

__Returns:__ `queueId` _String_

*   The [[Queue.id]] for the Queue object which resumed the queue.

__Returns:__ `global` _Boolean_

*   A flag to indicate if the resume is global or local.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('resumed', (queueId, global) => {
  console.log('Queue resumed: ' + queueId)
  console.log('Resumed global: ' + global)
})

```

## Description

The `resumed` event is raised when a Queue object has been resumed after calling the [[Queue.resume]] method. Use the `global` argument to determine if the resume is applying to the entire queue or just the local Queue object.

