## Description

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

