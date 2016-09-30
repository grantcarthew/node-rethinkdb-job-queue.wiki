## Documentation Needing Updates

*   Example document showing how to query the tables using the RethinkDB explorer.
*   dateEnable needs adding to Job Options
*   [[Job.addLog]] now supports log, string, or object.
*   Job now has setTimeout, setPriority, setRetryMax, setRetryDelay, setDateEnable
*   [[Job.createLog]] needs to explain adding properties.
*   [[Queue.createLog]] api change. Need string, object, options overwrite.
*   Job fluent api documents need to be created.

These documents need q.createJob updated to the new API;

*   [[Queue.addJob]]
*   [[Queue.cancelJob]]
*   [[Queue.getJob]]
*   [[Queue.removeJob]]
*   [[Tutorial]]

Also, check all '.createJob(' calls.