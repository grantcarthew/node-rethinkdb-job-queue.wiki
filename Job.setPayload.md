## Method Signature

### Job.setPayload(Data)

__Parameter:__ `Data` - Any object or value you need for the job to be processed.

__Returns:__ `this` being the Job object.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

job.setPayload('my job data')

```

## Description

This is an option way of adding job data to your Job objects. Originally it was the only way to add data to your jobs until I realized how flexible it is to be able to decorate your jobs with any properties you like. I left the `setPayload` method in the API because it is so simple.

When calling `Job.setPayload()` internally the method just takes your data and assigns it to the `payload` property of the object. It is probably interesting to note that the `payload` property does not exist until this method is called. This means you can completely ignore `Job.setPayload()` if you would prefer to add more descriptive properties.
