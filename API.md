## Description

There are two main public object within `rethinkdb-job-queue` being the Queue object and the Job object.

The Queue object is the main interface for `rethinkdb-job-queue`. You use the Queue to create Job objects and also to add the Job objects to the job queue. The Queue is also used to process your jobs.

Job objects are stored in the RethinkDB database and contain the details or data required for your job processing. 

## Queue API

| API                          | Type     | Description                                            |
|------------------------------|----------|--------------------------------------------------------|
| [[Queue.createJob]]          | Method   | Used to create one or many Job objects                 |
| [[Queue.addJob]]             | Method   | Adds Job objects to the queue for processing           |
| [[Queue.process]]            | Method   | Accepts your processing handler function               |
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
| [[Queue.concurrency]]        | Property | Maximum number of concurrent jobs __[Read Only]__      |
| [[Queue.paused]]             | Property | Pause state of the Queue                               |
| [[Queue.idle]]               | Property | Idle state of the Queue                                |



## Job API

| API                 | Description                                  |
|---------------------|----------------------------------------------|
| [[Job.setPayload]]  | Adds job data to a `payload` property        |
| [[Job.setProgress]] | Updates the jobs progress                    |

