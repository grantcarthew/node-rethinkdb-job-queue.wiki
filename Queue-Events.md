## Description

The `rethinkdb-job-queue` Queue object supports raising [Node.js Events](https://nodejs.org/api/events.html). Please see the [[Queue API]] document for a list of the supported events.

Depending on the [changeFeed](https://github.com/grantcarthew/node-rethinkdb-job-queue/wiki/Queue-Options#queue-changefeed-option) [[Queue option|Queue Options]] the events will either be local to the Queue object, or global for the whole queue.

 