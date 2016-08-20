## Event Details

### Subject: `Queue`

### Signature: `(qid)`

__Returns:__ `qid` _String_

*   The [[Queue.id]] for the Queue object which has been dropped.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('dropped', (qid) => {
  console.log('Queue dropped: ' + qid)
})

```

## Description

The `dropped` event is raised when a Queue object is dropped by calling the [[Queue.drop]] method. This is a local process event only.

