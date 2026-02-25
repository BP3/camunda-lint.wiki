Running the linter relies on:
- Mounting the project path
- Configure the relevant path(s) using environment variable(s)

 <br/>
 <br/>

The simplest lint command is:
```shell
docker run -it --rm \
  --mount type=bind,src=<my-project-path>,dst=/project \
  -e PROJECT_PATH=/project \
  ghcr.io/bp3/camunda-lint lint
```

 <br/>
 <br/>

This will run the linter with a few assumptions:

1. Any error will trigger an interrupting exit (code 1)

2. Show any log data with logging level >= `INFO`

3. Any files to be linted, be it bpmn or dmn, will be in any directory under the provided project path.

4. Validate whether there are `*lintrc` config files on the project path. If not, then default to the following lint configurations:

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

**NOTE:** As hinted above, it's possible to just run one of the linters instead of both: `lint = bpmnlint + dmnlint`

 <br/>

**WARNING:** If running the `lint` option and the first linter finds errors, the execution stops there.

 <br/>
 <br/>



TBD