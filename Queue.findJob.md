## Method Signature

### `Queue.findJob(predicate)`

__Parameter:__ `predicate` _Object or Function_

*   `predicate` can be a simple object or a complex function.

__Returns:__ `Array`

*   If your `predicate` is successful, an `Array` of Job objects will be returned. If not and empty `Array` is returned.

__Example:__

```js

q.findJob({ email: 'batman@batcave.org' }).then((jobs) => {
  // jobs will either be an empty array
  // or an array of Job objects that have an
  // email property equal to 'batman@batcave.org'
}).catch(err => console.error(err))

```

## Description

One of the most flexible methods on the Queue objects is the `Queue.findJob`. This method exposes the full and rich [filter](https://www.rethinkdb.com/api/javascript/filter/) functionality of the RethinkDB database.

Using the `Queue.findJob` method you can extract information about the jobs in the queue. Here is a quick list of information you could obtain using `Queue.findJob`.

*   Confirm a job has not already been added to the queue (ensure unique job).
*   Get all jobs related to a common task.
*   Get all `failed` or `terminated` jobs.
*   Produce reports on any job data.

