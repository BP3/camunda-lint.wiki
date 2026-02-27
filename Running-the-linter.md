## Running the camunda-lint

### Running the linter relies on:
- Mounting the project path
- Configure the relevant path(s) using environment variable(s)

 <br/>
 <br/>

### The simplest lint command is:
```shell
docker run -it --rm \
  --mount type=bind,src=<my-project-path>,dst=/project \
  -e PROJECT_PATH=/project \
  ghcr.io/bp3/camunda-lint lint
```
`PROJECT_PATH` is required!
Output is echo'd to the screen (see options below if you want to the output to a file).

When you specify `lint` as the command then the container will run the `bpmnlint` and `dmnlint` commands one after the other as separate passes over the project files. Otherwise you can specify `bpmnlint` or `dmnlint` as the command to run just that linter.

 <br/>
 <br/>

### This will run the linter with a few assumptions:

1. Show any log data with logging level >= `INFO`
1. Any files to be linted, be it bpmn or dmn, will be in any directory under the provided project path.
1. Validate whether there are `*lintrc` config files on the project path. If not, then default to the following lint configurations:

```javascript
// BPMN
{
  extends: ['bpmnlint:recommended', 'plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended'],
  rules: {},
  moddleExtensions: {
    zeebe: 'zeebe-bpmn-moddle/resources/zeebe.json'
  }
}
```

```javascript
// DMN
{
  extends: ['dmnlint:recommended'],
  rules: {}
}
```

 <br/>

**NOTE:** As hinted above, it's possible to just run one of the linters instead of just using the lint command: `lint = bpmnlint + dmnlint`

**WARNING:** If running the `lint` command and the first linter finds errors, the execution stops there.

 <br/>
 <br/>

## Available commands

Simply put, the following commands are available:
- help
- sbom
- lint
- bpmnlint
- dmnlint

### Command :: help

The help command simply outputs the help text:
```shell
$ docker run -it --rm \
  ghcr.io/bp3/camunda-lint help

A CI/CD automation wrapper for linting a Camunda 8 Web Modeler project.

Usage: [COMMAND]

Available Commands:
  lint               Apply lint to BPMN + DMN file
  bpmnlint           Apply lint to just the BPMN files
  dmnlint            Apply lint to just the DMN files
  sbom               Generate the SBOM for the linters

The configuration options for the commands are defined in environment variables
as this is intended to run as part of a CI/CD pipeline.
See https://github.com/BP3/camunda-lint for more details.
```

 <br/>

### Command :: sbom

The `sbom` command will output the Software Bill Of Materials in json format.
```shell
$ docker run -it --rm \
  ghcr.io/bp3/camunda-lint sbom

{
  "$schema": "http://cyclonedx.org/schema/bom-1.6.schema.json",
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
...
```

 <br/>

### Command :: lint, bpmnlint, dmnlint

The `lint` command runs both linters and will output the result of running each linter in turn.
It is also possible to just run either `bpmnlint` or `dmnlint` individually.

```shell
$ docker run -it --rm \
  --mount type=bind,src=<my-project-path>,dst=/project \
  -e PROJECT_PATH=/project \
  ghcr.io/bp3/camunda-lint lint

INFO: Initializing the BPMN rules for linting (if needed)
INFO: ---------------------------------------------------
INFO: Installing the BPMN lint runner dependencies
INFO: ---------------------------------------------------
INFO: Installing plugins referenced by /app/.bpmnlintrc: [ @BP3/bpmnlint-plugin-bpmn-rules ]
INFO: Plugins installed successfully.
INFO: Running the BPMN linter
INFO: ---------------------------------------------------
--- Linting Summary ---
Total Files Linted: 2
Total Errors: 1
Total Warnings: 9
-----------------------
⚠️  Warning, /project/Process_AcceptRequest.bpmn, Activity_083u9ws, @BP3/bpmn-rules/activity-with-default-id, Activity has a default id. Please provide a significant id!
...
```


 <br/>
 <br/>

## Additional options

Options are set with environment variables when running the docker image.
The available options are:

- Project Files :: PROJECT_PATH, BPMN_PATH, DMN_PATH

- Report output :: BPMN_REPORT_FILEPATH, DMN_REPORT_FILEPATH

- Report output format :: REPORT_FORMAT

- Include ad-hoc rules :: BPMN_RULES_PATH, DMN_RULES_PATH

- Show all logging :: VERBOSE

 <br/>

### Option :: Project Files :: PROJECT_PATH, BPMN_PATH, DMN_PATH

There are 3 ways to provide the path for the files to be linted:
- `BPMN_PATH` sets the path where the bpmn linter will expect all the `bpmn` files to be
- `DMN_PATH` sets the path where the dmn linter will expect all the `dmn` files to be
- `PROJECT_PATH` sets the path for both linters to be the same, so all `bpmn` and `dmn` will be expected under the same directory.

**NOTE:** The files can be in any directory under the provided path, the patterns used are:
- `./**/*.bpmn`
- `./**/*.dmn`

 <br/>

### Option :: Report output :: BPMN_REPORT_FILEPATH, DMN_REPORT_FILEPATH

Running the linters will always generate a report for each linter.
These options allow to have a report per linter to be available.
Please provide the full path to use for each, for example:
```shell
$ docker run -it --rm \
  --mount type=bind,src=<my-project-path>,dst=/project \
  -e PROJECT_PATH=/project \
  -e BPMN_REPORT_FILEPATH=/project/output/bpmn-lint-report.json \
  -e DMN_REPORT_FILEPATH=/project/output/dmn-lint-report.json \
  ghcr.io/bp3/camunda-lint lint

...
INFO: JSON report saved to: /project/bpmn-lint-report.json
...
INFO: JSON report saved to: /project/dmn-lint-report.json
...
```

 <br/>

### Option :: Report output format :: REPORT_FORMAT

Building on the previous options, `BPMN_REPORT_FILEPATH` and `DMN_REPORT_FILEPATH`, it's possible to have the report in one of several formats:
- html
- json
- junit

```shell
$ docker run -it --rm \
  --mount type=bind,src=<my-project-path>,dst=/project \
  -e PROJECT_PATH=/project \
  -e BPMN_REPORT_FILEPATH=/project/output/bpmn-lint-report \
  -e DMN_REPORT_FILEPATH=/project/output/dmn-lint-report \
  -e REPORT_FORMAT=html
  ghcr.io/bp3/camunda-lint lint

...
INFO: HTML report saved to: /project/bpmn-lint-report.html
...
INFO: HTML report saved to: /project/dmn-lint-report.html
...
```

 <br/>

### Option :: Include ad-hoc rules :: BPMN_RULES_PATH, DMN_RULES_PATH

It is possible to run ad-hoc rules as part of the linting process.
To do so, just make sure to provide the path where to find the rules, e.g.:

```shell
docker run -it --rm \
  --mount type=bind,src=<my-project-path>,dst=/project \
  -e PROJECT_PATH=/project \
  -e BPMN_RULES_PATH=/project/rules/bpmn \
  -e DMN_RULES_PATH=/project/rules/dmn \
  -e REPORT_FORMAT=html
  ghcr.io/bp3/camunda-lint lint
```

 <br/>

### Option :: Show all logging :: VERBOSE

This option enables all logging to be rendered:

```shell
$ docker run -it --rm \
  --mount type=bind,src=<my-project-path>,dst=/project \
  -e PROJECT_PATH=/project \
  -e VERBOSE=true \
  ghcr.io/bp3/camunda-lint lint

DEBUG: Running linter for BPMN with path: /project
INFO: Initializing the BPMN rules for linting (if needed)
INFO: ---------------------------------------------------
DEBUG: Checking if /project/.bpmnlintrc exists...
...
```
