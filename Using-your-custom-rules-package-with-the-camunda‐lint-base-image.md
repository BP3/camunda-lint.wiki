## Run the linter with custom rules package

Configure the package in the `lintrc` file. Example using `.bpmnlintrc`:
```json
{
  "extends": [
    "bpmnlint/recommended",
    "plugin:@BP3/bpmlint-plugin-bpmn-rules/recommended",
    "plugin:@my-org-scope/bpmnlint-plugin-my-lint-rules/my-ruleset"
  ],
  "rules": {}
}
```

The command stays the same:
```shell
docker run -it --rm \
  --mount type=bind,src=$(PWD),dst=/project \
  -e PROJECT_PATH=/project \
  bp3global/camunda-lint lint
```

Inside the container:
```
/project
- .bpmnlintrc    => bpmnlint configuration from above
- ...
```

When `camunda-lint` runs and finds any dependencies it doesn't know it'll record them and use `npm install` to install them.


> [!IMPORTANT]
> To be able to use `npm install` it'll be required to publish the package as described [here](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages)

> [!NOTE]
> It's possible to have plugin names without the `bpmnlint-plugin` prefix, <br/>
> however we've observed occasional issues when not using it.

> [!TIP]
> See [create-bpmnlint-plugin](/nikku/create-bpmnlint-plugin) and [bpmnlint-plugin-example](/bpmn-io/bpmnlint-plugin-example) <br/>
> on how to create and develop a custom rules package / plugin
