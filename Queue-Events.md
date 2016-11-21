## Description

The `rethinkdb-job-queue` Queue object supports raising [Node.js Events](https://nodejs.org/api/events.html). For a full list of supported events use the menu on the right or see the [[Queue API]] document.

Depending on the [changeFeed](https://github.com/grantcarthew/node-rethinkdb-job-queue/wiki/Queue-Options#queue-changefeed-option) Queue option, the events will either be local to the Queue object, or global for the whole queue.

With this in mind, if you are not interested in events from other worker Queue objects, when you create your local Queue object make sure you set the [changeFeed](https://github.com/grantcarthew/node-rethinkdb-job-queue/wiki/Queue-Options#queue-changefeed-option) option to false.

## Examples

All of the following examples use only the [[completed|Event.completed]] event. Again, for a full list of supported events use the menu on the right or see the [[Queue API]] document.

_Note: These examples are not full examples because they do not include the code to create a job and add it to the queue._

### Local Event

This example will raise the [[completed|Event.completed]] event when a job is completed for the local Queue object only.

```js

const Queue = require('rethinkdb-job-queue')

const qOptions = {
  changeFeed: false
}

const q = new Queue(null, qOptions)

q.on('completed', (queueId, jobId, isRepeating) => {
  console.log('Job completed: ' + jobId)
})

```

### Global Event

This example will raise the [[completed|Event.completed]] event when any job in the queue is completed. This includes jobs processed by the local Queue object or any other Queue object on the same machine or distributed across multiple machines.

```js

const Queue = require('rethinkdb-job-queue')

const qOptions = {
  changeFeed: true // This is the default and is not required
}

const q = new Queue(null, qOptions)

q.on('completed', (queueId, jobId, isRepeating) => {
  console.log('Job completed: ' + jobId)
})

```
