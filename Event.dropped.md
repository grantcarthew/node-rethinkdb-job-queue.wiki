## Event Details

### Subject: `Queue`

### Signature: `(queueId)`

__Returns:__ `queueId` _String_

*   The [[Queue.id]] for the Queue object which has been dropped.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('dropped', (queueId) => {
  console.log('Queue dropped: ' + queueId)
})

```

## Description

The `dropped` event is raised when a Queue object is dropped by calling the [[Queue.drop]] method. This is a local process event only.

