## Description

To process jobs within `rethinkdb-job-queue` you need to supply a handler function to [[Queue.process]].

This handler function should look something like this:

```js

const worldPeace = require('world-peace')

function myJobProcessor (job, next, onCancel) {

  // job will hold the values you need to process the job.
  worldPeace.addSuperHero(job.hero)

  worldPeace.process().then((success) => {
    // If the job processing succeeds, call next with the results.
    return next(success)
  }).catch((err) => {
    // If the job processing fails, call next with an error.
    return next(err)
  })

}

```