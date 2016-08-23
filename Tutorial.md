## How do I process jobs?

To really understand how to use `rethinkdb-job-queue` we need to go through a real example. In this document we will see how to send emails using the [Nodemailer](https://nodemailer.com/) SMTP client.

The example we are going through will be very similar to the one on the [README](https://github.com/grantcarthew/node-rethinkdb-job-queue) document with a little more detail.

This example is broken down into the following parts.

*   [Installation](#installation)

## Installation

### Install RethinkDB

The `rethinkdb-job-queue` requires an installation of [RethinkDB](https://www.rethinkdb.com/). Please follow the [installation procedure](https://www.rethinkdb.com/docs/install/) for your operating system to get RethinkDB up and running.

### Install Node.js / NPM

Once you have RethinkDB installed you will need an installation of [Node.js](https://nodejs.org/en/). Follow the [installation procedure](https://nodejs.org/en/download/) for Node.

Now that you have Node.js installed you will also have the "Node Package Manager" or [NPM](https://www.npmjs.com/) package installed. NPM is bundled with the Node.js installation package. Using the `npm` command line tool you can continue the installation.

### Install `rethinkdb-job-queue`

If you are adding `rethinkdb-job-queue` to an existing project then change directory to that projects root directory. If you are starting from scratch you may want to initialize a project using [npm init](https://docs.npmjs.com/cli/init). Either way get into the directory you would like to install `rethinkdb-job-queue`.

Finally we install `rethinkdb-job-queue` by typing the following into the command line.

```js

npm install rethinkdb-job-queue --save

```

### Install Nodemailer

Seeing as this example it using the [Nodemailer](https://nodemailer.com/) package you will also need to install Nodemailer as follows.

```js

npm install nodemailer --save

```

At this point we have all the programs and packages installed that we need to start coding.

## Create Email Module

To make this a complete tutorial we need to modularize our code. In this section we are going to make a node module that returns a function we can use to email a new user to confirm their email address.

### Create the Module

To start with, create a new file in your project called 'sendMail.js'.

### Require Modules

At the top of the `email.js` file add the following code.

```js

const Queue = require('rethinkdb-job-queue')
const transporter = require('rethinkdb-job-queue')

```



