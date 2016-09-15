## Property Details

### Usage: Read Only

__Get:__ _Boolean or Number_

*   Returns the configured value for [[removeFinishedJobs|Queue-Master#remove-finished-jobs]]

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let rfj = q.removeFinishedJobs
// rfj === 15552000000

```

## Description

For detail on what the `removeFinishedJobs` value is used for, see the [[Queue Options]] document and the [[Queue Master|Queue-Master#remove-finished-jobs]] document.
