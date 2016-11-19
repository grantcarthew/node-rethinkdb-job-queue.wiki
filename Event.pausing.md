## Event Details

### Subject: `Queue`

### Signature: `(queueId, global)`

__Returns:__ `queueId` _String_

*   The [[Queue.id]] for the Queue object which is pausing the queue.

__Returns:__ `global` _Boolean_

*   A flag to indicate if the pause is global or local.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('pausing', (queueId, global) => {
  console.log('Queue pausing: ' + queueId)
  console.log('Pause global: ' + global)
})

```

## Description

The `pausing` event is raised when a Queue object is being paused by calling the [[Queue.pause]] method. Use the `global` argument to determine if the pause is applying to the entire queue or just the local Queue object.

Because the [[Queue.pause]] method waits for running jobs to finish, it could be some time before the Queue object is paused. You can use the `pausing` event to do some tidy up before the Queue object is completely paused.

