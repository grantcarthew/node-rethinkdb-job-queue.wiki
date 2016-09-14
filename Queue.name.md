## Property Details

### Usage: Read Only

__Get:__ _String_

*   The currently configured `name` of the Queue object and database table.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue(null, { name: 'Email' })
let currentName = q.name
// currentName === 'Email'

```

## Description

For detail on what the `name` value is used for, see the [[Queue Options]] document.