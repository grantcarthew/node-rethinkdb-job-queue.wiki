## Property Details

### Usage: Read Only

__Get:__ _Boolean_

*   Returns `true` or `false` depending on if the Queue object is idle or not.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let isIdle = q.idle
// isIdle === true

```

## Description

This is a convenience method on top of [[Queue.running]]. By getting the `Queue.idle` property the [[Queue.running]] jobs value is checked and if `running` is equal to zero a `true` value is returned. Anything other than zero and the Queue object is not in an idle state.

