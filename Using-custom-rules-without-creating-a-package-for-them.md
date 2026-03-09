## Run the linter with ad-hoc rules

It's possible to configure `camunda-lint` to use ad-hoc `javascript` rule files. <br/>
Make sure to have the files under your project folder, e.g.:
```
/project
+ lint
  + bpmn
    - tasksWithoutUsers.js
  + dmn
    - unresolvedExpressions.js
- ...
```

When running, just provide the corresponding configurations for BPMN and DMN:
```shell
docker run -it --rm \
  --mount type=bind,src=${PWD},dst=/project \
  -e PROJECT_PATH=/project \
  -e BPMN_RULES_PATH=/project/lint/bpmn \
  -e DMN_RULES_PATH=/project/lint/dmn \
  ghcr.io/bp3/camunda-lint lint
```

> [!IMPORTANT]
> The javascript rules must be coded exporting a check function as shown in the [bpmnlint-plugin-example](/bpmn-io/bpmnlint-plugin-example):
> ```javascript
> module.exports = function() {
>   function check(node, reporter) {
>     if (node['$type'] === 'bpmn:ManualTask') {
>       reporter.report(node.id, 'Element has disallowed type bpmn:ManualTask');
>     }
>   }
>   return { check: check };
> };
> ```

> [!TIP]
> It is also possible to include dependencies. <br/>
> Make sure to add the corresponding `package.json` with those dependencies to include them:
> ```
> /project
> + lint
>   + bpmn
>     - tasksWithoutUsers.js
>     - package.json
>   + dmn
>     - unresolvedExpressions.js
>     - package.json
> - ...
> ```
