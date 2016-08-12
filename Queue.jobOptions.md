## Summary

The Queue jobOptions property is used to define the default options for new jobs created with [[Queue.createJob]]. You do not need to change the default job options using this property. Only use it if you are not happy with the builtin defaults.

## Read Write Syntax

### `Queue.jobOptions = {}`

__Requires:__ A JavaScript object populated with the new job options.

### `const defaults = Queue.jobOptions`

__Returns:__ The current default job options as a JavaScript object.



