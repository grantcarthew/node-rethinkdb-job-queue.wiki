## Property Details

### Usage: Read Only

__Get:__ _Number_

*   Returns the configured value for [[limitJobLogs|Queue-Options#queue-limitjoblogs-option]]

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let limit = q.limitJobLogs
// limit === 1000

```

## Description

For detail on what the `limitJobLogs` value is used for, see the [[Queue Options]] document and the [[Job Repeat]] document.
