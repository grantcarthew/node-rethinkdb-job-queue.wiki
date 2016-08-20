## Event Details

### Subject: `Queue`

### Signature: `(qid)`

__Returns:__ `qid` _String_

*   The [[Queue.id]] for the Queue object which has been stopped.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('stopped', (qid) => {
  console.log('Queue stopped: ' + qid)
})

```

## Description

The `stopped` event is raised when a Queue object is stopped by calling [[Queue.stop]] or the [[Queue.drop]] methods. This is a local process event only.

