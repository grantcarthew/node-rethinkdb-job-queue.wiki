## Method Signature

### `Job.getCleanCopy(priorityAsString)`

__Parameter:__ `priorityAsString` _Boolean_ _OPTIONAL_

*  Returns the [[priority value|Job Options]] as a string if set to `true`.

__Returns:__ `Object`

*   Holds a copy of the jobs properties.

__Example:__

```js

let jobData = job.getCleanCopy()
// jobData.priority will be a number.

```

## Description

This method is mostly used within the `rethinkdb-job-queue` to save the jobs to the database. You can use this method if you want a copy of the job properties.

The returned job object has all methods and the reference to the owning Queue object removed leaving only the job properties.

If you pass in a boolean `true` to the `priorityAsString` parameter, the returned object will have its `priority` value set as a string. If you don't need a string value for `priority` then leave this parameter out or set it to `false`. See the [[Job Options]] document for more detail.

## Examples

The following is an example of what will be returned by `Job.getCleanCopy` when passing in a `true` value to `priorityAsString`. The property `priority` would be the number 40 if we did not set `priorityAsString` to `true`.

```js

{ dateCreated: 2016-08-17T00:31:39.155Z,
  dateEnable: 2016-08-17T00:31:39.155Z,
  id: 'c7f759f2-53b7-4fa4-9cce-d45edbf23541',
  log:
   [ { date: 2016-08-17T00:31:39.280Z,
       message: 'Job added to the queue',
       queueId: 'WebDev:rjqJobQueue:rjqJobList:7210:01139a04-7c54-4e09-8a66-54fde8c5a059',
       retryCount: 0,
       status: 'waiting',
       type: 'information' } ],
  payload: 'job data goes here',
  priority: 'normal',
  progress: 0,
  queueId: 'WebDev:rjqJobQueue:rjqJobList:7210:01139a04-7c54-4e09-8a66-54fde8c5a059',
  retryCount: 0,
  retryDelay: 600000,
  retryMax: 3,
  status: 'waiting',
  timeout: 300000 }

```

This example is simply showing how to call `Job.getCleanCopy`. Notice the `priorityAsString` parameter is not being passed. The returned `priority` value will be 40.

```js

const Queue = require('rethinkdb-job-queue')
const queue = new Queue()

const job = queue.createJob()
const cleanCopy = job.getcleanCopy()

```
