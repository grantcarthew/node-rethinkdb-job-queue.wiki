## Description

There are two main public object within `rethinkdb-job-queue` being the Queue object and the Job object.

The Queue object is the main interface for `rethinkdb-job-queue`. You use the Queue to create Job objects and also to add the Job objects to the job queue. The Queue is also used to process your jobs.

Job objects are stored in the RethinkDB database and contain the details or data required for your job processing. 

## Queue API Documents

| API                 | Description                                  |
|---------------------|----------------------------------------------|
| [[Queue.createJob]] | Used to create one or many Job objects       |
| [[Queue.addJob]]    | Adds Job objects to the queue for processing |
| [[Queue.process]]   | Accepts your processing handler function     |

## Job API Documents

| API                 | Description                                  |
|---------------------|----------------------------------------------|
| [[Job.setPayload]]  | Adds job data to a `payload` property        |
| [[Job.setProgress]] | Updates the jobs progress                    |

