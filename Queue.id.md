## Property Details

### Usage: Read Only

__Get:__ _String_

*   Returns a complex id string used to identify the Queue object process.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let id = q.id
// As an example the id will be similar to this
// id === 'WebDev:rjqJobQueueTests:rjqJobQueueTestJobs:11797:2ff3db65-ffef-4a9b-a932-b6ac8bcc48a0'

```

## Description

The Queue object `id` property is a very important value for internal use within `rethinkdb-job-queue`.

From a consumers point of view, you probably will not need the `Queue.id` unless something is going wrong with your job processing. If there is something going wrong you can use the `Queue.id` to determine which Queue object made changes to the job in the queue.

The `id` value is created from the following colon separated information.

*   Server Name
*   Database Name
*   Table or Queue Name
*   Node.js Process Id
*   Generated UUID

During job updates to the queue database table the `Queue.id` is recorded against the [[Job.queueId]] property. Also every time a [[Job log|Job.addLog]] entry is added to a job in the database, the `Queue.id` is added to the log entry.

One of the ways the `Queue.id` is used internally is to determine if queue changes, via the RethinkDB [[changeFeed|Queue Options]], have been made by the local Queue object or not. By doing this each Queue object within your code will raise events for the whole queue rather than just local events.

See the [[Queue Events]] document for more detail.


