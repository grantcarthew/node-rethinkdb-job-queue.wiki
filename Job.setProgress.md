## Method Signature

### `Job.setProgress(Number)`

__Parameter:__ `Number` - An integer between 0 and 100 representing percentage processed.

__Returns:__ `Promise` => `true`

__Example:__

```js

job.setProgress(30).catch((err) => {
  console.error(err)
})

```

## Description

The `Job.setProgress` method carries out two very important tasks; inform the queue of the jobs progress, and reset the job timeout algorithm.

### Job Progress

Some jobs within your code may get processed so quickly that updating the progress of the job in the queue is pointless. Other jobs may take many minutes or more to process. On these long jobs it may be worth informing the queue that the job is progressing nicely.

By calling the code `job.setProgress(38)` a database update query is performed changing the progress value of the job in the queue backing table to a value of 38 percent. If there are other Queue objects assigned to the same queue, and they have the [[changeFeed option|Queue Options]] enabled, they will be alerted to the progress of the jobs.

__Warning:__ It is very important to be aware that EVERY call to `Job.setProgress` is writing to the RethinkDB database. Consider only updating the progress every 10 seconds or every minute.

Do you need to update the progress of the job anyway? Maybe not. If none of the other Queue objects you have distributed need to know about the progress of each job then you can ignore updating the progress.

Hang on. There is more to `Job.setProgress` than just informing the queue of the jobs progression. Keep reading below.

## Reset Job Timeout

The other major function of calling `Job.setProgress` is resetting the job timeout algorithm.\

### Why should I care about resetting the job timeout?

When you create jobs in `rethinkdb-job-queue` you can configure a [[job timeout option|Job Options]]. This value is set to 300 seconds by default which is five minutes.

If you are processing lots of long running jobs that have a varying degree of time to complete, it is possible for a job to be processed past its configured `timeout` value.

If this happens the Queue object processing your job will update the job to a status of 'failed' and depending on the [[job options|Job Options]] will be delayed for retry.

This is a bad situation to occur and can easily be avoided by calling `Job.setProgress` periodically during the job processing withing the `timeout` period.





