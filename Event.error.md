## Event Details

### Subject: `Queue` or `Job`

### Signature: `(err)`

__Returns:__ `err` _Object_

*   The Node.js Error object with details about the exception.
*   The id of the Queue object that raised the error is attached to the error object `err.queueId`.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('error', (err) => {
  console.log('Queue Id: ' + err.queueId)
  console.error(err)
})

```

## Description

The `error` event is raised whenever an error is detected within the `rethinkdb-job-queue` module. This is a local Queue object event.
