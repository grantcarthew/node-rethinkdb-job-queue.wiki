## Event Details

### Subject: `Queue`

### Signature: `(qid)`

__Returns:__ `qid` _String_

*   The [[Queue.id]] for the Queue object which has been paused.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('paused', (qid) => {
  console.log('Queue paused: ' + qid)
})

```

## Description

The `paused` event is raised when a Queue object is paused by calling the [[Queue.pause]] method. This is a local process event only.

