## Event Details

### Subject: `Queue` or `Job`

### Signature: `(queueId, err)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that raised the error.

__Returns:__ `err` _Object_

*   The Node.js Error object with details about the exception.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('error', (queueId, err) => console.error(err))

```

## Description

The `error` event is raised whenever an error is detected within the `rethinkdb-job-queue` module. This is a local Queue object event.
