## Description

Prior to v2.3.0 of `rethinkdb-job-queue` there was only one way to query or find jobs in the queue base on a job property. Using [[Queue.findJob]] is slow because it does not utilize an index in the database.

By using the [[Job.name]] property you can apply a label to your jobs which are backed by an index. This improves the retrieval speed of named jobs and reduces the load on the RethinkDB database.

__Warning:__ The `name` property of queue jobs is not guaranteed to be unique. Use the automatically generated [[Job.id]] and [[Queue.getJob]] for unique job access.

You can use the [[Job.name]] property for a number of purposes. Here are just a few ideas:

*   Grouping jobs based on a common name value. Consider using multiple queues for this.
*   Processing [[complex jobs|Complex Job]].
*   Using [[Queue.containsJobByName]] to test job existence.

## Related Documents

*   [[Complex Job]] - How you can use the job name property to perform advanced job processing.
*   [[Job.name]] - The name property details.
*   [[Job.setName]] - Helper method to set the job name property.
*   [[Queue.findJobByName]] - Use the `name` index to find named jobs.
*   [[Queue.containsJobByName]] - Test if the named job exists.

