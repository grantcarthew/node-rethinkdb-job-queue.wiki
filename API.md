## Description

There are two main public object within `rethinkdb-job-queue` being the Queue object and the Job object.

The Queue object is the main interface for `rethinkdb-job-queue`. You use the Queue to create Job objects and also to add the Job objects to the job queue. The Queue is also used to process your jobs.

Job objects are stored in the RethinkDB database and contain the details or data required for your job processing. 

## Queue API

| API                  | Type     | Description                                        |
|----------------------|----------|----------------------------------------------------|
| [[Queue.createJob]]  | Method   | Used to create one or many Job objects             |
| [[Queue.addJob]]     | Method   | Adds Job objects to the queue for processing       |
| [[Queue.process]]    | Method   | Accepts your processing handler function           |
| [[Queue.name]]       | Property | (Read Only) The name of the Queue (Database Table) |
| [[Queue.id]]         | Property | (Read Only) The Queue identification string        |
| [[Queue.host]]       | Property | (Read Only) The RethinkDB host name or IP address  |
| [[Queue.port]]       | Property | (Read Only) The RethinkDB access port number       |
| [[Queue.db]]         | Property | (Read Only) The RethinkDB database name            |
| [[Queue.r]]          | Property | (Read Only) The rethinkdbdash instance             |
| [[Queue.connection]] | Property | (Read Only) Alias for `Queue.r`                    |
| [[Queue.changeFeed]] | Property | (Read Only) The Queue change feed instance         |
| [[Queue.master]]     | Property | (Read Only) The Queue master status                |


## Job API

| API                 | Description                                  |
|---------------------|----------------------------------------------|
| [[Job.setPayload]]  | Adds job data to a `payload` property        |
| [[Job.setProgress]] | Updates the jobs progress                    |

