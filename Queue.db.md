## Property Details

### Usage: Read Only

__Get:__ _String_

*   The currently configured `db` or database name for the Queue object.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue({ host: 'db01.company.com' })
let currentHost = q.host
// currentHost === 'db01.company.com'

```

## Description

For detail on what the `db` value is used for, see the [[Queue Options]] document.