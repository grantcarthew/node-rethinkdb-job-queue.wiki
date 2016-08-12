## Description

There are two main public objects within `rethinkdb-job-queue` being the Queue object and the Job object.

The Queue object is the main interface for `rethinkdb-job-queue`. You use the Queue to create Job objects and also to add the Job objects to the job queue. The Queue is also used to process your jobs.

Job objects are stored in the RethinkDB database and contain the details or data required for your job processing. 

## Queue API

| API                          | Type     | Description                                            |
|------------------------------|----------|--------------------------------------------------------|
| [[Queue.jobOptions]]         | Property | Defines the default options applied to new jobs        |
| [[Queue.createJob]]          | Method   | Used to create one or more Job objects                 |
| [[Queue.addJob]]             | Method   | Adds Job objects to the queue for processing           |
| [[Queue.process]]            | Method   | Accepts your processing handler function               |
| [[Queue.getJob]]             | Method   | Returns updated jobs from the Queue                    |
| [[Queue.cancelJob]]          | Method   | Permanently cancel one or more jobs in the Queue       |
| [[Queue.removeJob]]          | Method   | Permanently removes one or more jobs from the Queue    |
| [[Queue.review]]             | Method   | Initiates the Queue review process                     |
| [[Queue.summary]]            | Method   | Produces a Queue status summary report object          |
| [[Queue.ready]]              | Method   | Indicates the ready state of the Queue                 |
| [[Queue.pause]]              | Method   | Use to pause the Queue                                 |
| [[Queue.resume]]             | Method   | Use to resume a paused Queue                           |
| [[Queue.reset]]              | Method   | Removes all jobs from the Queue or empties the Queue   |
| [[Queue.stop]]               | Method   | Stops the Queue for graceful shutdown                  |
| [[Queue.drop]]               | Method   | Stops the Queue and drops the database table           |
| [[Queue.name]]               | Property | Name of the Queue (Database Table) __[Read Only]__     |
| [[Queue.id]]                 | Property | Queue identification string __[Read Only]__            |
| [[Queue.host]]               | Property | RethinkDB host name or IP address __[Read Only]__      |
| [[Queue.port]]               | Property | RethinkDB access port number __[Read Only]__           |
| [[Queue.db]]                 | Property | RethinkDB database name __[Read Only]__                |
| [[Queue.r]]                  | Property | The rethinkdbdash instance __[Read Only]__             |
| [[Queue.connection]]         | Property | Alias for `Queue.r` __[Read Only]__                    |
| [[Queue.changeFeed]]         | Property | Queue change feed instance __[Read Only]__             |
| [[Queue.master]]             | Property | Queue master status __[Read Only]__                    |
| [[Queue.masterInterval]]     | Property | The master Queue review interval __[Read Only]__       |
| [[Queue.removeFinishedJobs]] | Property | Queue clean up configuration __[Read Only]__           |
| [[Queue.running]]            | Property | Number of jobs being processed __[Read Only]__         |
| [[Queue.concurrency]]        | Property | Maximum number of concurrent jobs                      |
| [[Queue.paused]]             | Property | Pause state of the Queue __[Read Only]__               |
| [[Queue.idle]]               | Property | Idle state of the Queue __[Read Only]__                |



## Job API

Note: Although the properties below do not indicate __[Read Only]__, do not change them without first looking at the documentation. They have not been made as getters or setters to facilitate serialization.

| API                          | Type     | Description                                            |
|------------------------------|----------|--------------------------------------------------------|
| [[Job.setPayload]]           | Method   | Adds job data to a `payload` property                  |
| [[Job.setProgress]]          | Method   | Updates the jobs progress                              |
| [[Job.getCleanCopy]]         | Method   | Returns a data copy without the Queue reference        |
| [[Job.createLog]]            | Method   | Creates a log object                                   |
| [[Job.addLog]]               | Method   | Saves a log entry against the job                      |
| [[Job.id]]                   | Property | The UUID for the job                                   |
| [[Job.priority]]             | Property | Priority value for the job                             |
| [[Job.timeout]]              | Property | The processing timeout value for the job               |
| [[Job.retryDelay]]           | Property | After failure, the delay before retry                  |
| [[Job.retryMax]]             | Property | Maximum number or job retries                          |
| [[Job.retryCount]]           | Property | How many times the job has been retried                |
| [[Job.progress]]             | Property | Percentage of progress for the job                     |
| [[Job.status]]               | Property | Current status for the job                             |
| [[Job.log]]                  | Property | Array of log entries                                   |
| [[Job.dateCreated]]          | Property | Date the job was created                               |
| [[Job.dateStarted]]          | Property | Date the job processing started                        |
| [[Job.dateFinished]]         | Property | Date the job processing finished                       |
| [[Job.queueId]]              | Property | Queue id that last updated the job                     |

