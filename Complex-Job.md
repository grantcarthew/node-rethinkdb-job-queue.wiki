## Description

### This document is not finished!!!!

Like many modules on the [NPM registry](https://www.npmjs.com/), `rethinkdb-job-queue` is a building block that you use within your application. Its primary function is to reliably process jobs in a distributed application framework. It can be used on a single server very successfully though.

If you have a need to process complex jobs `rethinkdb-job-queue` may do the job for you. To help you decide, this document will describe some of the different ways you can employ the queue. The document is broken down into the following complex job processing types:

*   [Fixed Multi-Part Job](#multi-part-job)
*   [Variable Multi-Part Job](#variable-multi-part-job)
*   [FIFO Job](#fifo-job)
*   [FILO Job](#filo-job)
*   [Incomplete Job](#incomplete-job)

By all means use `rethinkdb-job-queue` if it meets your requirements, however please use the right tool for the right job. Consider other options before making a decision.

## Fixed Multi-Part Job

If you have a complex job that has a fixed number of processing tasks, the best way to handle these tasks in your application is by building the task logic into your application. If you break the high level task down into individual steps or jobs you can then rely on `rethinkdb-job-queue` to process those lower level jobs for you.

Here is an example of the logic required to build an application that has a complex registration process. The registration process requires three sub-tasks to be performed to complete the workflow as follows:

*   Send registration activation email.
*   Register user with third party service provider.
*   Send confirmation email.

With the above three tasks we can use `rethinkdb-job-queue` to manage each task by creating three distinct queues; `ActivationEmail`, `SPRegistration`, and `ConfirmationEmail` queues.

For the management of the higher level task you will need to build this logic into your application and use your applications database to save each state. You could add another queue for the higher level application logic also however this will not be described below.

The application logic would go something like this;

1.   User registers on your web application.
2.   Your application saves the registration to your application database (not the job queue).
3.   In the same code that you save the registration to your database, initiate a job within the `ActivationEmail` queue to send an account activation email. Use database transactions for reliability.
4.   At the completion of the `ActivationEmail` queue job, update the registration state in your application database.
5.   Wait for the user to click the activation link.
6.   After the user activates the new account, update the registration state in your application database.
7.   In the same code that you update the registration state, initiate a job within the `SPRegistration` queue to register the new account with the third party service. Again, use database transactions for reliability.
8.   At the completion of the `SPRegistration` queue job, update the registration state in your application database.
9.   In the same code that you update the registration state, initiate a job within the `ConfirmationEmail` queue to send a congratulations or confirmation email to the new user.
10.   At the completion of the `ConfirmationEmail` queue job, update the registration state to completed in your application database.

Please see the [[Tutorial]], [[Queue Constructor]], [[Queue PubSub]], [[Job Processing]], and [[Queue.process]] documents for more detail.

## Variable Multi-Part Job

If you have jobs that can vary widely in the number of tasks required to process the jobs, there are a couple of ways you could approach this.

#### Dynamically Create New Queues

With this approach you could create large numbers of queues to maintain the high level job. This in turn will create large numbers of tables within the database. This is not a problem from a storage perspective because RethinkDB has [no hard limit](https://rethinkdb.com/limitations/) on the number of tables you can place into a database. It may cause issues within Nodejs.

This approach would only be useful if the high level job did not need the job tasks to be processed in any particular order.

#### Use Named Jobs

Using three features of `rethinkdb-job-queue` you could process each high level job as a single job within the job queue.

Using the [[Job.name]] property in conjunction with [[Queue.findJobByName]] and the [[part processing|Queue.process#partly-completed-or-delayed-job-v220]] to maintain a queue job for each high level job. This queue job would contain all the tasks within the job. As each task gets completed update the job in the queue.

## FIFO Job

[First In First Out](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics))

## FILO Job

[First In Last Out](https://en.wikipedia.org/wiki/Stack_(abstract_data_type))

## Incomplete Job




