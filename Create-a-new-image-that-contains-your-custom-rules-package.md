This setup creates a Docker image that extends camunda-lint with custom linting rules and configuration. By using `camunda-lint` as the base image, it enables automated linting of BPMN/DMN files.

### Project structure

```
your-project/
│
├── bpmn/
│   └── diagram.bpmn
│   └── .bpmnlintrc
├── rules/
│   └── my-custom-rule.js
├── Dockerfile
```

### Configuration file bpmnlintrc

The .bpmnlintrc file is a configuration file that defines which linting rules are applied when analyzing BPMN/DMN files. It specifies the rule set to extend (such as bpmnlint:recommended) and allows custom rules to be added by referencing them with their configured names. Custom rules can be enabled, disabled, or assigned specific severity levels (e.g., "error", "warn", or "off"), making it possible to tailor the linting process to project-specific modeling standards.

```json
{
  "extends": "bpmnlint:recommended",
  "rules": {
    "bp3-dynamic-rules/my-custom-rule": "error"
  }
}
```

### Custom linting rule
Custom linting rules are placed in the rules directory. Each rule is defined as a JavaScript file that exports a rule object compatible with bpmnlint.
For example, a simple custom rule (my-custom-rule.js) might look like:

```js
module.exports = function() {
  return {
    check: function(node, reporter) {
      if (node.$type === 'bpmn:Task' && !node.name) {
        reporter.report(node.id, 'All tasks should have a name.');
      }
    }
  };
};
```

### Dockerfile

The Dockerfile defines the build instructions for creating a custom linting image. It starts from the camunda-lint base image, then copies custom rule files and the .bpmnlintrc configuration into the appropriate directories within the container. This ensures that, when the container runs, it uses the specified rules and configuration to lint BPMN or DMN files according to project requirements.


```dockerfile
FROM ghcr.io/bp3/camunda-lint:latest

COPY rules/ /app/bp3-dynamic-rules/rules/
COPY bpmn/.bpmnlintrc /app/bp3-dynamic-rules/.bpmnlintrc
```

### Building the custom Docker image

Execute the following command in the project root directory:


```
docker build -t custom-camunda-lint .
```

### Run the linter in Docker
To lint BPMN files, execute:

```console
docker run -it --rm \
    --mount type=bind,src=$(PWD),dst=/project \
    -e PROJECT_PATH=/project \
    custom-camunda-lint \
    lint
```

* BPMN files are mounted into the container
* The environment variable PROJECT_PATH is set to /project
* Replace `custom-camunda-lint` with the desired image name if different


Linting output:
```console
INFO: Initializing the BPMN rules for linting (if needed)
INFO: ---------------------------------------------------
INFO: Installing the BPMN lint runner dependencies
INFO: ---------------------------------------------------
INFO: Installing plugins referenced by /project/.bpmnlintrc: [  ]
INFO: Plugins installed successfully.
INFO: Running the BPMN linter
INFO: ---------------------------------------------------
--- Linting Summary ---
Total Files Linted: 1
Total Errors: 1
Total Warnings: 0
-----------------------
❌  Error, /project/diagram.bpmn, Activity_0gp5ovh, bp3-dynamic-rules/my-custom-rule, All tasks should have a name.
INFO: JSON report saved to: /app/lint-report.json
ERROR: Found 1 error(s).
```