## Property Details

### Usage: Read Only

__Get:__ _False or Number_

*   Returns either `false` or a `Number` depending how you configured the [[Queue Options]].

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let masterInterval = q.masterInterval
// masterInterval === 15552000000

```

## Description

For detail on what the `masterInterval` value is used for, see the [[Queue Options]] document and the [[Queue Master]] document.
