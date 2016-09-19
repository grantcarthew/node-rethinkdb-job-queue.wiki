## Description

This method is one of the most powerful methods within `rethinkdb-job-queue`. It enables you to customize an existing job in the queue any way you like.

Here is a short list of possible uses for `Job.update`.

*   Re-running a `completed`, `cancelled`, or `terminated` job. See [[Job Reanimation]].
*   Adding more data or detail to a job.
*   Removing data or properties from a job.
*   Fixing job processing.
*   Disable a job. See [[Disable Job]].