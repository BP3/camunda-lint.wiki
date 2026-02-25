Running the linter relies on:
- Mounting the project path
- Configure the relevant path(s) as environment variable(s)

The simplest lint command is:
```shell
docker run -it --rm \
  --mount type=bind,src=<my-project-path>,dst=/project \
  -e PROJECT_PATH=/project \
  ghcr.io/bp3/camunda-lint lint
```

This will run the linter with a few assumptions:

1. Any files to be linted, be it bpmn or dmn, will be in any directory under the provided project path.

2. Validate whether there are config files on the project path. If not generate default lint configurations for both BPMN and DMN linting:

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

3. Show any log data with logging level >= INFO

TBD