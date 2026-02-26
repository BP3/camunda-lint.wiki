Mount your project files into the `camunda-lint` container.
There is no particular restriction on where you mount your project - in the examples below you will see us using `/project`.

 <br/>

`camunda-lint` will the recurse through all the directories looking for files that it can apply linting to.
You may provide a `.bpmnlintrc` or `.dmnlintrc` file, to control rules as described in the
[bpmnlint](https://github.com/bpmn-io/bpmnlint?tab=readme-ov-file#configuration) and 
[dmnlint](https://github.com/bpmn-io/dmnlint?tab=readme-ov-file#configuration) documentation.

 <br/>

A typical project will have the following layout

```
+ my-process-project
  + .bpmnlintrc
  + .dmnlintrc
  + model
    + process.bpmn
    + rules.dmn
  + lint
    + bpmn
      + tasksWithoutUsers.js
    + dmn
      + unresolvedExpressions.js
    + output
  + spec
    + bpmn.feature
    + dmn.feature
```

 <br/>

To run the linter on the files in this project then use the following commands
```shell
cd my-process-project

# Use the "help" command to see options
docker run -it --rm ghcr.io/bp3/camunda-lint help
A CI/CD automation wrapper for linting a Camunda 8 Web Modeler project.

Usage: [COMMAND]

Available Commands:
  lint               Apply lint to BPMN + DMN files
  bpmnlint           Apply lint to just the BPMN files
  dmnlint            Apply lint to just the DMN files
  sbom               Generate the SBOM for the linters

The configuration options for the commands are defined in environment variables
as this is intended to run as part of a CI/CD pipeline.
See https://github.com/BP3/camunda-lint for more details.
```

 <br/>

The simplest example/command to run the linters is:

```shell
docker run -it --rm \
  --mount type=bind,src=${PWD},dst=/project \
  -e PROJECT_PATH=/project \
  ghcr.io/bp3/camunda-lint lint
```