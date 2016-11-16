## Description

To test and build the `rethinkdb-job-queue` package you need to run scripts. These scripts are managed in the [package.json](https://github.com/grantcarthew/node-rethinkdb-job-queue/blob/master/package.json) file as [npm scripts](https://docs.npmjs.com/cli/run-script).

The best source of information about the scripts is to review the `scripts` section of the [package.json](https://github.com/grantcarthew/node-rethinkdb-job-queue/blob/master/package.json) file and learn from that. To get you started though, this document lists the common useful scripts below.

To use the below commands from the command line, change directory into the location you have `rethinkdb-job-queue` installed and type the command.

| Command Line       | Description                                                                         |
|--------------------|-------------------------------------------------------------------------------------|
| `npm test`         | Integration tests                                                                   |
| `npm run tv`       | Integration tests with verbose output                                               |
| `npm run tc`       | Single integration test eg: `npm run tc jobOptions`                                 |
| `npm run tcd`      | Single integration test with debug eg: `npm run tcd jobOptions`                      |
| `npm run lint`     | [JavaScript Standard Style](http://standardjs.com/) linting                         |
| `npm run coverage` | Produces a coverage report using [Istanbul](https://github.com/gotwarlost/istanbul) |
| `npm run build`    | Transpiles the `src` directory to the `dist` directory                              |
| `npm run upgrade`  | Upgrades the projects dependency packages                                           |
