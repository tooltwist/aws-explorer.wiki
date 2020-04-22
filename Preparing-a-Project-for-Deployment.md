To deploy a Tooltwist



Docker build

util directory

test script

juice client

installing config files

### Build Details
If the top level directory of your project contains a directory named `build-details.js` then the build pipeline will inject details of the current build. The `version` and `commitMsg` are the hash and latest log message of the git commit being built, and `buildNo` is a sequential number for each run of the pipeline.

The `identifier` is any value the dev team would like to see in a healthcheck, to help them identify which version is running.

```js
/*
 *	The build version details get injected into this
 *	file during a Tooltwist build pipeline.
 */
export default {
  buildNo: '___INSERT_BUILD_NUMBER_HERE___',
  version: '___INSERT_VERSION_HERE___',
  commitMsg: '___INSERT_COMMITMSG_HERE___',
  identifier: 'Autonomous alleycats'
};
```
