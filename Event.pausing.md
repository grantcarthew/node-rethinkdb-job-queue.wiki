## Event Details

### Subject: `Queue`

### Signature: `(qid)`

__Returns:__ `qid` _String_

*   The [[Queue.id]] for the Queue object which is being paused.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('pausing', (qid) => {
  console.log('Queue pausing: ' + qid)
})

```

## Description

The `pausing` event is raised when a Queue object is being paused by calling the [[Queue.pause]] method. This is a local process event only.

Because the [[Queue.pause]] method waits for running jobs to finish, it could be some time before the Queue object is paused. You can use the `pausing` event to do some tidy up before the Queue object is completely paused.

