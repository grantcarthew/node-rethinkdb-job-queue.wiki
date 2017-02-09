## Method Signature

### `Queue.findJobByName(name, raw)`

__Parameter:__ `name` _String_

*   `name` can be any string value.

__Parameter:__ `raw` _Boolean_

*   True to return raw database data rather than a Job object

__Returns:__ `Promise` => `Array`

*   An `Array` of Job objects or an empty `Array`.
*   If you set `raw`, an `Array` of generic JavaScript objects.

__Example:__

```js

q.findJobByName('superman').then((jobs) => {
  // jobs will either be an empty array
  // or an array of Job objects that have an
  // name property equal to 'superman'
}).catch(err => console.error(err))

```

## Description

To find generic jobs within the queue you can use the [[Queue.findJob]] method. It has one major drawback though, it doesn't use database indexes. This is why the [[Job.name]] property and [[Job.setName]] methods were added to `rethinkdb-job-queue` in v2.3.0.

When you assign names to jobs you give yourself a fast method of being able to retrieve those jobs based on a custom string value. By calling `Queue.findJobByName` you are searching the jobs in your queue table using a database index. This makes `Queue.findJobByName` very fast with minimum load placed on the RethinkDB database.

__Warning:__ All jobs with the same `name` value will be returned by the `Queue.findJobByName` method. This means you may get either an empty array `[]`, an array with one job `[job]`, or an array with many jobs, `[job1, job2, job3]`.

If you are after a unique signature for your jobs, use the automatically generated [[Job.id]]. Ids are guaranteed to be unique.

## Examples

This example creates a job with a `name` value of 'superman'. It then finds that job.

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

let job = q.createJob().setName('superman')
// job.name === 'superman'

// findJobByName will return any job that has job.name === 'superman'
q.findJobByName('superman').then((supermen) => {
  if (supermen.length === 1) {
    // Do something with superman
  } else {
    // Is this an error?
  }
}).catch(err => console.error(err))

```

## Related Documents

*   [[Queue.containsJobByName]] - This is a job name existence test method.
*   [[Job.name]] - The `name` property details.
*   [[Job.setName]] - Helper method to set the job name.
*   [[Complex Job]] - Describes how to process complex jobs.
