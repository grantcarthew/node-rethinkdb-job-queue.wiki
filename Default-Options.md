## Queue and Job default options

Creating a queue and job without customizing the options.

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
const job = q.createJob('job data')

```

The queue above will have the following properties:

-   host: 'localhost'
-   port: 28015
-   db: 'rjqJobQueue'
-   name: 'rjqJobList'
-   master: true
-   masterInterval: 300
-   changeFeed: true
-   concurrency: 1
-   removeFinishedJobs: 180

The above job will have the following properties:

-   priority: 'normal'
-   timeout: 300
-   retryMax: 3
-   retryDelay: 600