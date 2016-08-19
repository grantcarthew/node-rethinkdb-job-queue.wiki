## Property Details

### Usage: Read Only

__Get:__ _Number_

*   The currently configured TCP `port` for the Queue object connection to the database.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue({ port: 4000 })
let currentPort = q.port
// currentPort === 4000

```

## Description

For detail on what the `port` value is used for, see the [[Queue Options]] document.