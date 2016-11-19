## Documentation Needing Updates

Last Updated: 2016-11-03

*   Consider adding `Related Documents` to other documents. Ref: [[Job.addLog]].
*   Look for references to the `job-add-log` and `jobAddLog`. Replace with `jobLog` and `job-log`.

Changes required when v2.0.0 is published:

*   Document `duration` and `repeatCount` on completed job logs.
*   Document how the [[Job Options]] conflict system works for repeatDelay and retryDelay.
*   update the job schema
*   Added [[Job.setRepeat]] and [[Job.setRepeatDelay]] to enable repeat jobs.
*   Added [[Job.repeat]] and [[Job.repeatDelay]] with full repeatable job tests.
*   Added a new [[Queue Option|Queue Options]] `databaseInitDelay`.

