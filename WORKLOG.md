## Documentation Needing Updates

Last Updated: 2016-11-03

*   Consider adding `Related Documents` to other documents. Ref: [[Job.addLog]].
*   Look for references to the `job-add-log` and `jobAddLog`. Replace with `jobLog` and `job-log`.

Changes required when v2.0.0 is published:

*   Change [[Job Editing]] to remove the reanimate details.
*   Document `duration` and `repeatCount` on completed job logs.
*   Document how the [[Job Options]] conflict system works for repeatDelay and retryDelay.

From the [[Change Log]] document:

*   Changed [[Queue.process]] `next()` to [Node.js style callback pattern](https://nodejs.org/api/errors.html#errors_node_js_style_callbacks) `next(err, result)`.
*   Renamed `Job.setProgress` to `Job.updateProgress`.
*   Added [[Queue.reanimateJob]] method.
*   Added [[Event.reanimated]] event.
*   Updated [[Event.error]] signature to include the [[Queue.id]] first then the error.
*   Updated [[Event.reset]] signature to include the [[Queue.id]] and totalRemoved.
*   Updated [[Event.reviewed]] signature to include the [[Queue.id]] and reviewed object.
*   Updated [[Event.added]] signature to include the [[Queue.id]] and [[Job.id]].
*   Updated [[Event.active]] signature to include the [[Queue.id]] and [[Job.id]].
*   Updated [[Event.processing]] signature to include the [[Queue.id]] and [[Job.id]].
*   Updated [[Event.completed]] signature to include the [[Queue.id]], [[Job.id]], and isRepeating.
*   Updated [[Event.failed]] signature to include the [[Queue.id]] and [[Job.id]].
*   Updated [[Event.terminated]] signature to include the [[Queue.id]] and [[Job.id]].
*   Updated [[Event.cancelled]] signature to include the [[Queue.id]] and [[Job.id]].
*   Updated [[Event.log]] signature to include the [[Queue.id]] and [[Job.id]].
*   Updated [[Event.progress]] signature to include the [[Queue.id]], [[Job.id]], and percent.
*   Updated [[Event.updated]] signature to include the [[Queue.id]] and [[Job.id]].
*   Updated [[pausing|Event.pausing]], [[paused|Event.paused]], and [[resumed|Event.resumed]] signature order to [[Queue.id]] and global.
*   Fixed removing event listeners when [[Queue.stop]] is called.
*   Improved [[Queue.summary]] query performance by adding a `status` index.
*   Migrated tests from [tape](https://github.com/tapjs/node-tap) to [tap](https://www.npmjs.com/package/tap).
*   Added [Istanbul](https://www.npmjs.com/package/istanbul) including a [code coverage report](https://cdn.rawgit.com/grantcarthew/node-rethinkdb-job-queue/master/coverage/lcov-report/index.html).
*   Updated [[Job.update]] to return a Promise resolving to the Job object.
*   Updated [[Job.updateProgress]] to return a Promise resolving to the Job object.
*   Added [[Job.setRepeat]] and [[Job.setRepeatDelay]] to enable repeat jobs.
*   Added [[Job.repeat]] and [[Job.repeatDelay]] with full repeatable job tests.
*   Added a new [[Queue Option|Queue Options]] `databaseInitDelay`.
*   Added a database initialization delay algorithm to the [db-assert](https://github.com/grantcarthew/node-rethinkdb-job-queue/blob/master/src/db-assert.js) module.