## Property Details

### Usage: Read Only

__Get:__ _String_

*   The currently configured `db` or database name for the Queue object.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue({ db: 'JobQueue' })
let currentDb = q.db
// currentDb === 'JobQueue'

```

## Description

For detail on what the `db` value is used for, see the [[Queue Options]] document.