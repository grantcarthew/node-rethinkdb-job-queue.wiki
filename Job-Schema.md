## Description

For reference purposes this document shows the schema of a job as it is saved in the RethinkDB database.

Below is a JSON representation of a job in the queue. This job contains valid data although it does not have any log entries.

_Note: The example here is describing the job schema only, not your own data for job processing. You can populate your jobs with any properties you like. See the [[Tutorial]] document for more detail._

```js

{
  dateCreated: 2016-09-19T03:07:44.394Z,
  dateEnable: 2016-09-19T03:12:44.451Z,
  dateFinished: 2016-09-19T03:07:44.469Z,
  dateStarted: 2016-09-19T03:07:44.451Z,
  id: '5127d082-fe7e-4e88-b1de-7093029695c3',
  log: []
  name: '5127d082-fe7e-4e88-b1de-7093029695c3',
  priority: 'normal',
  processCount: 1
  progress: 0,
  queueId: 'WebDev::rjqJobQueueTestJobs:1942:ebc89e54-f7d3-40a1-952a-3bb152d154ce',
  repeat: false,
  repeatDelay: 300000,
  retryCount: 0,
  retryDelay: 600000,
  retryMax: 3,
  status: 'completed',
  timeout: 300000
}

```

Following is a breakdown of all of the job properties and a brief description of what they are used for. Click on the document links inline for more detail.

*   `dateCreated`: The date is added when the [[job is created|Queue.createJob]] and should never change.
*   `dateEnable`: Jobs [[will not be processed|Delayed Job]] until the current date is past this date.
*   `dateFinished`: Records the date when a job [[completes, fails, gets cancelled, or is terminated|Job Status]].
*   `dateStarted`: The date the [[job processing|Queue.process]] was last started. It may be a retry start date.
*   `id`: The document id within the RethinkDB database.
*   `log`: An array of log entries created from within the Queue object or by using [[Job.addLog]].
*   `name`: A string value used to identify the job. See the [[Job Name]] document for more detail.
*   `priority`: A [[number|Job Options#job-priority-option]] representing the processing order of the jobs.
*   `processCount`: The number of times the job has been processed or attempted to be processed.
*   `progress`: The user reported progress for the job. Updated with [[Job.updateProgress]].
*   `queueId`: A [[string representing the Queue object|Queue.id]] that last updated the job in the database.
*   `repeat`: Whether the job will [[repeat|Job Repeat]].
*   `repeatDelay`: The delay between [[repeats|Job Repeat]].
*   `retryCount`: A record of the number of [[retry attempts|Job Retry]] the job has had.
*   `retryDelay`: The time delay in milliseconds before failed jobs will be [[retried|Job Retry]].
*   `retryMax`: The maximum number of [[retries|Job Retry]] before the job is terminated.
*   `status`: The current [[status|Job Status]] of the job.
*   `timeout`: How [[long the job can be processed|Job Retry]] for before it is considered failed.

## Why is this Important?

Although `rethinkdb-job-queue` supports a search feature by calling [[Queue.findJob]] and [[Queue.findJobByName]], you can use the job schema above and the RethinkDB driver to build your own search functionality. Apart from searching you could augment the jobs in the database any way you like.

The RethinkDB driver is available to you by calling [[Queue.r]]. Once you have that you can use the [RethinkDB API](https://www.rethinkdb.com/api/javascript/) and the [rethinkdbdash API](https://github.com/neumino/rethinkdbdash) to interact with the job documents in the database.

As an example of how flexible this can be, you could search the database for jobs that have been completed and [[change the properties of the jobs|Job Editing]] to rerun them.

Please refer to the [RethinkDB](https://www.rethinkdb.com/) and [rethinkdbdash](https://github.com/neumino/rethinkdbdash) documentation for more detail.
