## Description

If you have a task that needs to be processed repeatedly on a specific schedule there are a [number of packages on NPM](https://npms.io/search?q=schedule) you can use to help you achieve this. However, if you need a job to repeat with a simple delay between each run, `rethinkdb-job-queue` can do this for you.

When you create a Job object you can set the [[repeat|Job Options#job-repeat-option]] and the [[repeatDelay|Job Options#repeatDelay]] options. These allow you to repeat the processing of jobs either for a fixed number of times or continuously.

By setting the `repeat` option to `true` the job will continually repeat after waiting for the `repeatDelay` time period. Alternatively, you can set the `repeat` option to a number and the job will be processed and then repeated the correct number of times.

If a job fails processing and has the [[retry options|Job Retry]] enabled, the job will follow the normal retry procedure. If the retries fail instead of transitioning to a `terminated` status, the job goes into a `waiting` status and the `retryDelay` will apply.

__Note:__ If the queue is not working hard the repeated processing of jobs will require the [[Queue Master]] review process to begin processing the job after the [[Job.repeatDelay]] time period.

__Note:__ Consider setting the Queue option [[limitJobLogs|Queue-Options#queue-limitjoblogs-option]] to a smaller number than the default `1000` log entries.

__Warning:__ Do not set the [[retryDelay|Job Options#job-retrydelay-option]] value too low unless the repeated job takes a long time to run. Judge the delay time related to the task as hand.

## Examples

The following example will repeat every minute with the assumption the job only take a few milliseconds to complete.

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

let job = q.createJob().setRepeat(true).setRepeatDelay(60000)
q.addJob(job).catch(err => console.error(err))

q.process((job, next, onCancel) => {
  // Process the job calling next on success.
  next(null, 'Yip yar!')
})

```

This example will process the job a total of 3 times by setting the [[repeat|Job Options#job-repeat-option]] option to 2. The job will be processed once and then repeated twice.

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()

let job = q.createJob().setRepeat(2)
q.addJob(job).catch(err => console.error(err))

q.process((job, next, onCancel) => {
  // Process the job calling next on success.
  next(null, 'Yip yar!')
})

```

## Related Documents

*   [[Job Options]]
*   [[Job Processing]]
*   [[Job.setRepeat]]
*   [[Job.setRepeatDelay]]
*   [[Job.repeat]]
*   [[Job.repeatDelay]]


