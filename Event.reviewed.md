## Event Details

### Subject: `Queue`

### Signature: `(queueId, reviewResult)`

__Returns:__ `queueId` _String_

*   The id of the Queue object that reviewed the database.

__Returns:__ `reviewResult` _Object_

*   The `reviewResult` object contains two properties, reviewed and removed.
*   The `reviewResult.reviewed` property holds the number of jobs changed for processing.
*   The `reviewResult.removed` property holds the number of jobs removed by the review process.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('reviewed', (queueId, reviewResult) => {
  console.log('Queue review process completed')
  console.log('Jobs reviewed: ' + reviewResult.reviewed)
  console.log('Jobs removed: ' + reviewResult.removed)
})

```

## Description

The `reviewed` event is raised whenever the [[Queue Master]] review process completes.
