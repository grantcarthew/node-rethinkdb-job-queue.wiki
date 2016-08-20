## Event Details

### Subject: `Queue`

### Signature: `(totalRemoved)`

__Returns:__ `totalRemoved` _Number_

*   The number of jobs removed from the queue by the [[Queue.reset]].

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

q.on('processing', (totalRemoved) => {
  console.log('Queue reset: ' + totalRemoved)
})

```

## Description

The `reset` event is raised whenever a Queue object resets the queue. This is a local Queue object event only. Other Queue objects would raise the [[removed event|Event.removed]] for each job removed from the queue.

See the [[Queue.reset]] method and the `changeFeed` [[queue option|Queue Options#queue-changefeed-option]] for more detail.
