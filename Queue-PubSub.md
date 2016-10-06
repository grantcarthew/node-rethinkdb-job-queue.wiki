## Description

Thanks to the [change feed](https://www.rethinkdb.com/api/javascript/changes/) technology build into RethinkDB, `rethinkdb-job-queue` can be a distributed system. Depending on how you configure the Queue object you can have either [Publisher nodes or Subscriber nodes](https://en.wikipedia.org/wiki/Publish–subscribe_pattern) running on the same host or spread across multiple hosts.

The configuration for a Publisher or Subscriber Queue object is very similar. The only difference is the Subscriber has the [[Queue.process]] method call passing your handler function.

This document describes the configuration for both a Publisher and Subscriber Queue object.

_Note: It is important to be aware that there is nothing wrong with using the same Queue object for both Publisher and Subscriber. This document is purely to highlight the configuration options for each._

## Publisher Queue Object

To create a Publisher you need to create the Queue object using the [[Queue Constructor]]. Two things define the Queue object as a Publisher; It [[adds jobs|Queue.addJob]] to the queue, and it does not have a [[process handler|Queue.process]].

This example creates a Queue object named `pub` used for adding jobs to the queue. It will not process jobs.

```js

const Queue = require('rethinkdb-job-queue')

const cxnOptions = {
  host: 'db01.domain.com',
  port: 12345,
  db: 'JobQueue'
}

const qOptions = {
  name: 'Registration',
  changeFeed: false
}

const pub = new Queue(cxnOptions, qOptions)

// Elsewhere in your code

const job = pub.createJob({ registrationData: 'Important Job Info' })
  .setTimeout(10000)

pub.addJob(job).catch(err => console.error(err))

```

Here are some points of interest for the Publisher example above.

*   The RethinkDB instance is located on a server called `db01.domain.com` at port `12345`.
*   The database name is `JobQueue`.
*   The queue name is `Registration`.
*   Change feed is disabled for the Publisher. They can be enabled if needed.
*   Jobs have a `registrationData` property.
*   Jobs are being added to the queue.

## Subscriber Queue Object

As with a Publisher, you need to create the Queue object using the [[Queue Constructor]] to create a Subscriber. Two things define the Queue object as a Subscriber; It does not add jobs to the queue, and it has a [[process handler|Queue.process]].

This example creates a Queue object named `sub` used for processing jobs in the queue. It will not add jobs to the queue.

```js

const Queue = require('rethinkdb-job-queue')

const cxnOptions = {
  host: 'db02.domain.com',
  port: 12345,
  db: 'JobQueue'
}

const qOptions = {
  name: 'Registration',
  changeFeed: true
}

const sub = new Queue(cxnOptions, qOptions)

sub.process((job, next) => {
  // Process your jobs here
  // Use the job.registrationData for job details
  console.dir(job.registrationData)
  // Call next() when complete.
  return next('Registration Completed')
})

```

Here are some points of interest for the Subscriber example above.

*   The RethinkDB instance is located on a server called `db02.domain.com` at port `12345`. For this example RethinkDB is configured with a cluster. It does not need to point to a different host.
*   The database name is `JobQueue`. This must be the same as the Publisher database name.
*   The queue name is `Registration`. This must be the same as the Publisher queue name.
*   Change feed is enabled for the Subscriber. If the change feed is not enabled the Subscriber will not process jobs added to the queue by other Queue objects unless a job is added locally.
*   Jobs use the `registrationData` property to carry out the work of the job.

## State Document

To enable global changes within `rethinkdb-job-queue` there is a [[State Document]] which gets updated with global state. This enables globally pausing, resuming, and restarting of Queue objects. See the [[State Document]] wiki page for more detail (I can't really call it a document here can I?).