## Property Details

### Usage: Read Only

__Get:__ _Boolean_

*   Returns `true` or `false` depending on if the [[change feed|Queue Events]] has been enabled or not.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let feedEnabled = q.changeFeed
// feedEnabled === true

```

## Description

For detail on what the `changeFeed` value is used for, see the [[Queue Options]] document.