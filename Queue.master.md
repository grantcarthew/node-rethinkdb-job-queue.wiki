## Property Details

### Usage: Read Only

__Get:__ _Boolean_

*   Returns `true` or `false` depending on if the Queue object is a [[Queue Master]].

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let isMaster = q.master
// isMaster === true

```

## Description

For detail on what the `master` value is used for, see the [[Queue Options]] document and the [[Queue Master]] document.