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

### DBWRKR Project

Found this: https://github.com/whyhankee/dbwrkr
It's a shame it was not around before I started work on the queue.

### Add [[Job.name]] to the arguments returned by the `Events`.

This was a feature I didn't think about adding when the `name` feature was added to jobs. Could be handy to have the job name in the returned events. This would probably change the public API though so would need some thought.

