## Run the linter with ad-hoc rules

It's possible to configure `camunda-lint` to use ad-hoc `javascript` rule files.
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

> [!TIP]
> It is also possible to have dependencies. <br/>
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