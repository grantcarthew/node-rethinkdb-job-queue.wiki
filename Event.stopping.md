## Event Details

### Subject: `Queue`

### Signature: `(queueId)`

__Returns:__ `queueId` _String_

*   The [[Queue.id]] for the Queue object which is being stopped.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('stopping', (queueId) => {
  console.log('Queue stopping: ' + queueId)
})

```

## Description

The `stopping` event is raised when a Queue object is stopped by calling the [[Queue.stop]] or the [[Queue.drop]] methods. This is a local process event only.

