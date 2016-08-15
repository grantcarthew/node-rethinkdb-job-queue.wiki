## Description

When creating the Queue object you can supply options to customize the way the queue works. Each one of these Queue object options is discussed below.

*   [db](#queue-db-option)
*   [name](#queue-name-option)
*   [host](#queue-host-option)
*   [port](#queue-port-option)
*   [masterInterval](#queue-masterinterval-option)
*   [changeFeed](#queue-changefeed-option)
*   [concurrency](#queue-concurrency-option)
*   [removeFinishedJobs](#queue-removefinishedjobs-option)

## Queue `name` Option

### Default value: `rjqJobList`

### Valid: Any string value. Don't use spaces.

The `name` option defines the name of the Queue, the Queue object, and the Table created in RethinkDB. You can create multiple Queue objects with different names causing multiple Tables to be created in the RethinkDB database.

### `name` Example

This example creates two queues using the default options except for the `name`. One of the queues is called 'registration' and the other 'video'. This example will create two Tables in the RethinkDB database called 'registration' and 'video'.

```js

const Promise = require('bluebird')
const Queue = require('rethinkdb-job-queue')
const regoQ = new Queue({ name: 'registration' })
const videoProcessQ = new Queue({ name: 'video' })

Promise.all([regoQ.ready(), videoProcessQ.ready()]).then(() => {
 // Use your Queue objects here
}).catch((err) => {
  console.error(err)
})

```

## Queue `host` Option

## Queue `port` Option

## Queue `db` Option

## Queue `masterInterval` Option

## Queue `changeFeed` Option

## Queue `concurrenty` Option

## Queue `removeFinishedJobs` Option




 