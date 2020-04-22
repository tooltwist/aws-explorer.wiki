To deploy a project into an environment created using the Tooltwist Cloudformation templates, two things are required:


1. Create a Dockerfile to build a fully functioning Docker image for your project.

2. Make sure your application uses [juice-client](https://www.npmjs.com/package/@tooltwist/juice-client) to access it's configuration information.

This second step is what makes it possible to run the same Docker images across multiple environments.


## Tips for creating the Docker image

Getting the build process running properly may require testing and modifying the build dozens of times. Fortunately Docker's caching means you don't have to run the entire build every time. After each step in the Dockerfile, Docker records a snapshot of it imagine. In subsequent builds Docker will skip all the build steps up to the point where something changes.

- Update the operating system and install any packages at the start.

- If you are using `npm` or equivalent, first ADD _only_ the package.json file, and then run you `npm install` or `yarn install` step. (You don't need small changes to source code files triggering an entire npm installs)

- ADD your full source code as late in the Dockerfile as possible.

- Use .dockerignore to avoid loading `node_modules` and all other directories not required for the build.

- Place a 'cache breaker' command such as `RUN echo 1` at an early point in Dockerfile, so you can force a build of everything after that point. Changing `1` to `2` will cause all subsequent steps to run.

Note that Docker caching works in the Code Pipeline as well, so following these steps will make the build pipeline complete faster as well. If you feel that the image is not building properly, or taking into account new Linux or npm packages, your cache-breaker can force a full rebuild.

## Configuration

The Tooltwist Cloudformation templates prepare an Amazon Secrets Manager secret each time you provision your project into a new environment. While running in ECS, you want you application to get it's configuration from the appropriate Secrets Manager secret. When you are developing on you local machine however, you want to use a regular configuration file. How to do this?

Firstly, **do not** modify your program to directly use secrets manager, as it causes complications during development. For example, if you go offline your application will be unable to access it's configuration. There are also costs to excessively access a Secrets Manager secret. Better to use a local config file.

The easiest way to do this is using [juice-client](https://www.npmjs.com/package/@tooltwist/juice-client), which allows you easily switch the location of your JSON config information.

Juice is controlled by an environment variable named `JUICE_CONFIG`. On your local machine you can instruct juice to get config information from a local file by setting it to `file:::path-to-file`. The service settings in ECS pre-configure the environment variable to point the the project's Secrets Manager secret, using `secrets_manager:::region:::secret-name`.

There is a third option to get configuration information from an environment variable, using `env:::environment-variable-name`. We rarely use this mode, how ever there is an option in ECS to load automatically load a secret into an environment variable. We prefer not to use this, as it is slightly less secure against hackers.


## So how do you use Juice?

Juice can run in two different modes.

In ***Embedded*** mode, you include juice-client in your program and use it to access configuration variables.

```js
import juice from '@tooltwist/juice-client';

const config = {
    host: await juice.string('db.host', juice.MANDATORY),
    port: await juice.integer('db.port', 3306),
    database: await juice.string('db.database', juice.MANDATORY),
    user: await juice.string('db.user', juice.MANDATORY),
    password: await juice.string('db.password', juice.MANDATORY)
}
```

The advantage of this approach is that the application can specify default values or whether a configuration value is mandatory. If a mandatory configuration variable is not provided the program will ungracefully exit. This is a safe way to ensure that your application is never started with an incomplete or invalid configuration.

In ***Template mode*** juice-client provides a CLI utility to create your configuration file from a template.

```bash
$ node node_modules/\@tooltwist/juice-client/bin/juice-cli.js install template-file config-file
```

In your template you specify where values need to be inserted, and they are brought in from the location specified by JUICE_CONFIG.

```json template config file
{
    "host": "$JUICE{db.host}",
    "port": $JUICE{db.port},
    "database": "$JUICE{db.database}",
    "user": "$JUICE{db.user}",
    "password": "$JUICE{db.password}"
}
```

Juice doesn't care about the content of file you are creating and can convert plain text and Unicode files.

***Please Note***: if you are using Template mode, you will need to run it when you Docker container starts, **not in Dockerfile**. It's purpose is to set up the environment specific configuration, not to bake the config into the image!

## Util directory
We typically create a directory named `util` or `util2` to contain the scripts for preparing the your Docker image. Example files and scripts can be found [here]().

| File | Purpose |
| ---- | ------- |
| dockerize/config.js-template | The template config file, used to create real config file |
| dockerize/start_inside_docker.sh | Called inside the Docker image, to start the application |
| util/build-on-docker | A script to run the Docker build (check `IMAGE_TAG` is correct) |
| util/JuiceConfig/config-for-docker.json | This is the configuration used when we test the Docker image on the local machine |
| util/test-in-docker-with-config-file | Start the Docker image on your local machine (check `IMAGE_TAG` is correct) |

The _dockerize_ files should be copied into your Docker image by the Dockerfile. The other files are just used for building and testing.

## Build Details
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

This file can then be incorporated into the response of your healthcheck. This will allow developers and support people to immediately determine what version of your application is running, by pinging your healthcheck URL.


## Deploying to ECS

Remember, when your project is deployed to an environment, it will need a JSON configuration in it's Secrets Manager secret. In a production environment the development team will not have access to the required config information, so will need to pass instructions to the person responsible for setting up the production system.

DO NOT GIVE THEM A COPY OF THE CONFIGURATION FROM A DEVELOPMENT MACHINE OR OTHER ENVIRONMENT

Giving them an existing configuration as a basis for creating a new configuration is prone to error, as it often results in the new environment accidentally accessing the database or other configuration information from the earlier environment.

A better solution is to use [Juice Configuration Manager](http://juiceconfig.com) to create a configuration template. Juice can also create a CLI script they can use to update Secrets Manager.

-oOo-