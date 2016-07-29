## Description

The Queue Master role in `rethinkdb-job-queue` is an integral role to ensure failed jobs get processed and the database is cleaned. It will perform three tasks within the job queue:

1.   Retry jobs if the queue worker node stops responding.
2.   Process delayed jobs if the queue is idle.
3.   Remove old completed or terminated jobs from the Queue.

### Failed Queue Worker

During normal queue operation, worker nodes processing jobs will detect when a job has taken too long and is operating past its `timeout` value. If this situation occurs the job status in the database is set to 'failed' and the job will be delayed based on the `retryDelay`, `retryCount`, and `retryMax` values. See [[Job Retry]] for more detail on the delay process.

However, if a queue worker node fails for any reason whilst working on a job, the job will not complete and will remain in the database with an `active` status causing an orphaned job.

To ensure the job is not forgotten, `rethinkdb-job-queue` has an option called `master` you can pass when creating a Queue. The `master` option defaults to `true` if not supplied. There should be at least one master node per queue.

> It is worth noting that only one master can be enabled per process. If the node process already has a Queue object that is a master, then creating more master Queues will not start more masters.

When a Queue object is a master, it will review the queue database backing table based on the `masterInterval` option which defaults to 310 seconds or 5 minutes and 10 seconds. This is 10 seconds past the default job timeout value of 300 seconds.

When the master node reviews the queue backing table, it looks for jobs that are `active` and past their `dateRetry` value which is set when the job is retrieved from the database and made active.

Again, for more detail on the `dateRetry` value see the [[Job Retry]] document.

If a job is in the database with a status of `active` and the current time is past the `dateRetry` value, this indicates the worker node has stalled or failed. The database review process will updated the job to a `timeout` status and the priority will be set to `retry` (a stored value of 1) which is the highest priority. The jobs `retryCount` value will also be incremented.

It is worth noting that the database review process is called when the `queue.process()` function is first called. This means that if you don't have a master queue, orphaned jobs will still be updated on process restart.

### Delayed Job Processing

In a busy queue the database will be queried often on completion of jobs to find more jobs to process. This includes finding jobs with a status of `waiting`, `timeout`, or `retry`.

If the last job in the queue fails and the `retryDelay` value is not 0, the jobs status will be set to 'retry' and the queue will enter an idle state.

Without something initiating the queue to process jobs, the last job will remain in the database until more jobs are added to the queue.

To prevent this situation from delaying the last job well beyond its `dateRetry` value, the Master Queue database review process completes by calling the queue process task. The queue process task will query the database discovering the delayed job and retrieve it for processing.

### Remove Old Jobs


