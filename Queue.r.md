## Property Details

### Usage: Read Only

__Get:__ _Object_

*   A reference to the RethinkDB driver called [RethinkDBDash](https://www.npmjs.com/package/rethinkdbdash).

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let noOfConnections = q.r.getPoolMaster().getLength()
console.log('RethinkDB connection count: ' + noOfConnections)

```

## Description

The `Queue.r` property returns the reference to the RethinkDB driver. For details about what you can do with the driver, see the [RethinkDBDash](https://www.npmjs.com/package/rethinkdbdash) package documentation.

You should never really need to use this property. It is just there for convenience.
