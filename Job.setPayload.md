## Method Signature

### Job.setPayload(Data)

__Parameter:__ `Data` _String_ _Number_ _Object_ _Array_

*   Any object or value you need for the job to be processed.

__Returns:__ `this`

*   A reference to the Job object.

__Example:__

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

job.setPayload('my job data')
// job.payload === 'my job data'

```

## Description

This is an optional way of adding job data to your Job objects. Originally it was the only way to add data to your jobs until I realized how flexible it is to be able to decorate your jobs with any properties you like. I left the `setPayload` method in the API because it is so simple.

When calling `Job.setPayload`, internally the method just takes your data and assigns it to the `payload` property of the Job object. It is probably interesting to note that the `payload` property does not exist until this method is called. This means you can completely ignore `Job.setPayload` if you would prefer to add more descriptive properties.

## Examples

### Using `Job.setPayload`

This example adds data in the form of a JavaScript object.

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

const hero = {
  name: 'Spider Man',
  primaryColour: 'Red',
  skills: [
    'Shoot Web',
    'Swing',
    'Climb Things',
    'Fast'
  ]
}

job.setPayload(hero)
// job.payload === hero

```

### Not Using `Job.setPayload`

This example adds data directly to the Job object. This is an alternative way of populating the job data onto the Job object.

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue()
let job = q.createJob()

job.name = 'Spider Man'
job.primaryColour = 'Red'
job.skills = [
  'Shoot Web',
  'Swing',
  'Climb Things',
  'Fast'
]

q.addJob(job).then(() => {
  return q.getJob(job.id)
}).then((savedJobs) => {
  let sJob = savedJob[0]
  // sJob.name === 'Spider Man'
  // sJob.primaryColour === 'Red'
  // sJob.skills === [
  //   'Shoot Web',
  //   'Swing',
  //   'Climb Things',
  //   'Fast'
  // ]
}).catch((err) => {
  console.error(err)
})

```