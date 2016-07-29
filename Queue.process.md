## Method Signature

### `Queue.process(Function)`

__Parameter:__ `Function` - A job processing function supporting two parameters, `job` and `next`.

The `Function` signature is `function (job, next) { }`

__Returns:__ `Promise` => `true` - This `Promise` is from `Queue.ready()` ensuring the Queue is in a ready state.

__Example:__

```js

q.process((job, next) => {
  // Process the job here, call next when done
}).catch((err) => {
  console.error(err)
})

```

## Description

This is the business end of `rethinkdb-job-queue` where your jobs get processed. Any type of job can be used with the Queue. From sending e-mails to processing files to training machine learning models.

The function you pass into `Queue.process()` will carry out your job tasks. The details required for your job can be obtained from the Job object that is passed into your process handler. If you populated your jobs with a `Job.recipient` property, then you use the `job.recipient` property in your handling function. If you used the [[Job.setPayload]] method to add data to your jobs, the use the `job.payload` property.

Whilst processing your job you can call the [[Job.progress]] method on the Job object to update the progress in the database. Be careful about how many times you call [[Job.progress]] because each call will touch the database. Another major feature of [[Job.progress]] is that it will reset the `dateRetry` property for the job in the database preventing a long running job from being classed as failed by the [[Queue Master]] process.

On completion of your processing call the `next(err, data)` function to let the Queue know you have completed the job or it has failed.

### `next(err, data)`

When your job has finished being processed you inform the Queue that the job has completed or failed by calling the `next()` function within your process handler.

#### Completed Job

If the job processing completed successfully, simply call `next()` with the first argument set to null. Pass in the job result as the second argument for logging purposes.

```js

next(null, 'Radiation levels are nominal')

```

#### Failed Job

If the job processing has failed, create a new error object and pass it in as the first argument. Optionally you can pass in the reason for the failure as the second argument for logging purposes.

```js

const err = new Error('Watch out for them gamma rays')
next(err, 'Radiation levels are spiking')

```

This will fail the job in the database and begin the [[Job Retry]] process.

#### Failed Job with Cancel

If the job is unrecoverable and you wish to cancel it preventing any retry attempt, populate the Error object with a `cancelJob` property containing a cancel reason message. If you don't want to supply a reason message, just set `cancelJob` to `true`.

```js

const err = new Error('Watch out for them gamma rays')
err.cancelJob = 'Turned into the big green guy'
next(err)

```

The `err.cancelJob` property is detected by the Queue and will change the jobs status from 'failed' to 'terminated' preventing retries.
