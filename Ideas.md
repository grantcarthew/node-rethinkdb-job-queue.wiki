## Description

This document is just a place to drop some ideas for future development.

### Save jobs to files

This popped up on a [Kue issue](https://github.com/Automattic/kue/issues/993).
Interesting idea.
Add an export option to the Queue object.

### Rate Limiting

Saw this on a [Bull PR](https://github.com/OptimalBits/bull/pull/395#discussion_r89953817) to add rate limiting.
Would be a good addition.

A [great discussion on Kue](https://github.com/Automattic/kue/issues/441) about rate limiting.

Now documented on [#61](https://github.com/grantcarthew/node-rethinkdb-job-queue/issues/61)

### Change `Events` argument to an object with job properties.

The events returned by the Queue object could contain more detail about the job. I suggest changing the event returned argument to be an object with many properties for all events.

### Cron Scheduled Jobs

Watching [this Bull issue](https://github.com/OptimalBits/bull/issues/252#issuecomment-298736058) for interest. 

### Change instantiation code

Don't know if this is worth worrying about however have a read here: https://github.com/grantcarthew/node-rethinkdb-job-queue/issues/74
It may be worth moving from a constructor `new Queue()` to a factory function `queueFactory.create()`.

### Update Test to support Async/Await

You would also migrate the test to [Jest](https://facebook.github.io/jest/). I'm very impressed with it.