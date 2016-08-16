### `createLog`

__Type:__ Method

__Returns:__ `Object`

__Parameters:__ `string` message.

Use `createLog` to get a basic schema populated with the jobs main properties. The returned `log` object will not be saved into the database until `job.addLog()` is called passing in the `log` object.

Once you have the `log` object, populate it with any values you would like to record for future reference prior to calling `job.addLog()`.
