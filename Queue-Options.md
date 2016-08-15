## Description

When creating the Queue object you can supply options to customize the way the queue works. Each one of these Queue object options is discussed below.

| Option                                                 | Type       | Default       |
|--------------------------------------------------------|------------|---------------|
| [host](#queue-host-option)                             | String     | `localhost`   |
| [port](#queue-port-option)                             | Integer    | `28015`       |
| [db](#queue-db-option)                                 | String     | `rjqJobQueue` |
| [name](#queue-name-option)                             | String     | `rjqJobList`  |
| [masterInterval](#queue-masterinterval-option)         | Integer    | `310` seconds |
| [changeFeed](#queue-changefeed-option)                 | Boolean    | `true`        |
| [concurrency](#queue-concurrency-option)               | Integer    | `1`           |
| [removeFinishedJobs](#queue-removefinishedjobs-option) | Bool / Int | `180` days    | 

## Queue `host` Option

### Default: `localhost`

### Valid: IP Address or DNS name of the RethinkDB server.

The `host` option can be ignored if you are running RethinkDB on the same machine as the nodejs service. If not, point the queue to the server you have RethinkDB running on.

### `host` Example

This example points the Queue object at an IP address:

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue({ host: '192.168.1.10' })

```

This example points the Queue object at a DNS name:

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue({ host: 'proddb.domain.com' })

```

***

## Queue `port` Option


***

## Queue `db` Option

### Default: `rjqJobQueue`

### Valid: Any string value. Don't use spaces.

Set the `db` option to be the name of your job database in RethinkDB. The `db` option will either create a new database if it does not exist, or use an existing database. If you would like your existing database to hold your job Tables, simple set the `db` option to the existing name you are using in RethinkDB.

__Important:__ There is no [[API]] call in `rethinkdb-job-queue` that can drop the database. The [[Queue.drop]] method only drops the queue Table in the database, not the database itself.

### `db` Example

```js

const Queue = require('rethinkdb-job-queue')
const q = new Queue({ db: 'JobQueue' })

```

***

## Queue `name` Option

### Default: `rjqJobList`

### Valid: Any string value. Don't use spaces.

The `name` option defines the name of the Queue, the Queue object, and the Table created in RethinkDB. You can create multiple Queue objects with different names causing multiple Tables to be created in the RethinkDB database.

__Important:__ It is highly recommended not to set the `name` option to the same name of an existing table in your database. The [[Queue.drop]] [[API]] call will drop the Table from the database. Always use a name related to the jobs you are processing.

### `name` Example

This example creates two queues using the default options except for the `name`. One of the queues is called 'registration' and the other 'video'. This example will create two Tables in the RethinkDB database called 'registration' and 'video'.

```js

const Queue = require('rethinkdb-job-queue')
const regoQ = new Queue({ name: 'registration' })
const videoProcessQ = new Queue({ name: 'video' })

```

***

## Queue `masterInterval` Option

***

## Queue `changeFeed` Option

***

## Queue `concurrenty` Option

***

## Queue `removeFinishedJobs` Option




 