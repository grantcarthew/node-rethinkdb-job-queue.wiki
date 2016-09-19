## Description

One of the most powerful and flexible methods within `rethinkdb-job-queue` is the [[Job.update]] method. It allows you, without restriction, to change any value of a job and save those changes back to the queue database.

This document will give you some examples of how you may use the [[Job.update]] method to perform advanced changes to jobs in the queue.

*   [Job Reanimation](#job-reanimation)
*   [Job Data Changes](#job-data-changes)
*   [Removing Job Data](#removing-job-data)
*   [Disable Job](#disable-job)