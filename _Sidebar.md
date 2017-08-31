## Main

*   [[Home]]
*   [[Installation]]
*   [[Examples]]
*   [[FAQ]]
*   [[Change Log]]

## How It Works

*   [[Introduction]]
*   [[Tutorial]]
*   [[Queue Constructor]]
*   [[Queue Connection]]
*   [[Queue Options]]
*   [[Queue PubSub]]
*   [[Queue Master]]
*   [[Queue Events]]
*   [[State Document]]
*   [[Job Processing]]
*   [[Job Options]]
*   [[Job Status]]
*   [[Job Retry]]
*   [[Job Repeat]]
*   [[Job Logging]]
*   [[Job Editing]]
*   [[Job Schema]]
*   [[Job Name]]
*   [[Complex Job]]
*   [[Delayed Job]]
*   [[Cancel Job]]
*   [[Error Handling]]

## Contributing

*   [[Contributing]]
*   [[Scripts]]
*   [[Debugging]]
*   [[Testing]]
*   [[Ideas]]
*   [Code of Conduct](https://github.com/grantcarthew/node-rethinkdb-job-queue/blob/master/CODE_OF_CONDUCT.md)

## API

*   [[Queue API]]
*   [[Job API]]

## Queue Methods

*   [[Queue.createJob]]
*   [[Queue.addJob]]
*   [[Queue.getJob]]
*   [[Queue.findJob]]
*   [[Queue.findJobByName]]
*   [[Queue.containsJobByName]]
*   [[Queue.cancelJob]]
*   [[Queue.reanimateJob]]
*   [[Queue.removeJob]]
*   [[Queue.process]]
*   [[Queue.review]]
*   [[Queue.summary]]
*   [[Queue.ready]]
*   [[Queue.pause]]
*   [[Queue.resume]]
*   [[Queue.reset]]
*   [[Queue.stop]]
*   [[Queue.drop]]
*   [[Queue.Job]]

## Queue Properties

*   [[Queue.host]]
*   [[Queue.port]]
*   [[Queue.db]]
*   [[Queue.name]]
*   [[Queue.r]]
*   [[Queue.id]]
*   [[Queue.jobOptions [R/W]|Queue.jobOptions]]
*   [[Queue.changeFeed]]
*   [[Queue.master]]
*   [[Queue.masterInterval]]
*   [[Queue.removeFinishedJobs]]
*   [[Queue.running]]
*   [[Queue.concurrency [R/W]|Queue.concurrency]]
*   [[Queue.paused]]
*   [[Queue.idle]]

## Queue Events

*   [[Event.ready]]
*   [[Event.added]]
*   [[Event.updated]]
*   [[Event.active]]
*   [[Event.processing]]
*   [[Event.progress]]
*   [[Event.log]]
*   [[Event.pausing]]
*   [[Event.paused]]
*   [[Event.resumed]]
*   [[Event.completed]]
*   [[Event.cancelled]]
*   [[Event.failed]]
*   [[Event.terminated]]
*   [[Event.reanimated]]
*   [[Event.removed]]
*   [[Event.idle]]
*   [[Event.reset]]
*   [[Event.error]]
*   [[Event.reviewed]]
*   [[Event.detached]]
*   [[Event.stopping]]
*   [[Event.stopped]]
*   [[Event.dropped]]

## Job Methods

*   [[Job.setName]]
*   [[Job.setPriority]]
*   [[Job.setTimeout]]
*   [[Job.setDateEnable]]
*   [[Job.setRetryMax]]
*   [[Job.setRetryDelay]]
*   [[Job.setRepeat]]
*   [[Job.setRepeatDelay]]
*   [[Job.updateProgress]]
*   [[Job.update]]
*   [[Job.getCleanCopy]]
*   [[Job.addLog]]
*   [[Job.getLastLog]]

## Job Properties

*   [[Job.id]]
*   [[Job.name]]
*   [[Job.priority]]
*   [[Job.timeout]]
*   [[Job.retryDelay]]
*   [[Job.retryMax]]
*   [[Job.retryCount]]
*   [[Job.repeat]]
*   [[Job.repeatDelay]]
*   [[Job.processCount]]
*   [[Job.progress]]
*   [[Job.status]]
*   [[Job.log]]
*   [[Job.dateCreated]]
*   [[Job.dateEnable]]
*   [[Job.dateStarted]]
*   [[Job.dateFinished]]
*   [[Job.queueId]]

## Documentation

*   [[WORKLOG]]

