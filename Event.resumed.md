## Event Details

### Subject: `Queue`

### Signature: `(qid)`

__Returns:__ `qid` _String_

*   The [[Queue.id]] for the Queue object which has been resumed.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('resumed', (qid) => {
  console.log('Queue resumed: ' + qid)
})

```

## Description

The `resumed` event is raised when a Queue object has been resumed after calling the [[Queue.resume]] method. This is a local process event only.

