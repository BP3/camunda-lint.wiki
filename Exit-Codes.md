`camunda-lint` is meant to be a step in a CI/CD pipeline, so its exit code is what decides whether that step passes.

| Exit code | When |
|---|---|
| `0` | No findings with severity `error`. Findings with severity `warn` or `info` are reported, but **never** fail the run. |
| `1` | At least one finding with severity `error`. |
| `1` | `camunda-lint` itself couldn't run: for example a `.bpmnlintrc` / `.dmnlintrc` that isn't valid JSON, a plugin that couldn't be installed, a [moddle extension](Configuring-the-Linters#moddle-extensions-in-moddleextensions) that couldn't be loaded, or a report that couldn't be written. The log says what went wrong. |

With `lint`, both linters always run, and the run fails if either of them finds an error.

To make a rule fail the run, set its severity to `error` in your `.bpmnlintrc` / `.dmnlintrc`. To stop a rule failing the run, set it to `warn`, `info` or `off`. See [Rule severities](Configuring-the-Linters#rule-severities-in-rules).

> [!WARNING]
> **"No files found" passes.** If there are no `.bpmn` / `.dmn` files where `camunda-lint` looks, it logs a warning but still exits with `0`:
> ```
> WARN: No files found matching the pattern: "/project/**/*.bpmn"
> WARN: No files found to lint.
> INFO: Linting completed successfully.
> ```
> So a wrong mount or working directory looks like a passing run. If your pipeline step passes suspiciously quickly, check the log for this warning, and see [Specifying Input](Specifying-Input).
