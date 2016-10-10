## Method Signature

### `Job.update(data, message, type, status)`

__Parameter:__ `data` _Object Optional_

*   Data that will be added to the update log entry `log.data` property.
*   __Default:__ An empty object.

__Parameter:__ `message` _String Optional_

*   String that will be added to the update log entry `log.message` property.
*   __Default:__ 'See the data attached to this log entry'

__Parameter:__ `type` _String Optional_

*   String that will be added to the update log entry `log.type` property. Typically `information`, `warning`, or `error`.
*   __Default:__ `information`

__Parameter:__ `status` _String Optional_

*   String that will be added to the update log entry `log.status` property.
*   __Default:__ The job current status.

__Returns:__ `Promise` => `true`

__Example:__

```js

job.update({ foo: 'bar'},
  'Job data changed',
  'warning',
  'active').catch(err => console.error(err))

```

## Warning 

The above signature is correct. The below text has not been update.

## Description

The `Job.update` method enables you to customise a job any way you like. See the [[Job Editing]] document for more detail.

## Example

This example changes the data of the job.

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

const job = q.createJob({ data: 'foo' })


return q.addJob(job).then(() => {
  return q.getJob(job)
}).then((jobs) => {
  jobs[0].data = 'bar'
  return jobs[0].update('Changed foo to bar')
}).catch(err => console.error(err))

```
