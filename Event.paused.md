## Event Details

### Subject: `Queue`

### Signature: `(queueId, global)`

__Returns:__ `queueId` _String_

*   The [[Queue.id]] for the Queue object which has paused the queue.

__Returns:__ `global` _Boolean_

*   A flag to indicate if the pause is global or local.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('paused', (queueId, global) => {
  console.log('Queue pause: ' + queueId)
  console.log('Pause global: ' + global)
})

```

## Description

The `paused` event is raised when a Queue object is paused by calling the [[Queue.pause]] method. Use the `global` argument to determine if the pause is applying to the entire queue or just the local Queue object.
