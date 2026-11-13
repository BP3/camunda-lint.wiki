## Run lint and see the output

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
        bp3global/camunda-lint lint
```

Each linter prints its progress, a `LINT RESULTS` summary and the list of issues found, and writes a report file (see [Get a report](#run-lint-and-get-a-report) below).

**Example output:** <br/><br/>
<img width="932" height="628" alt="camunda-lint-console-output-example-2" src="https://github.com/user-attachments/assets/b2477c82-1e81-47b4-9221-4fcf036fec03" />

<details>
<summary>Example output text:</summary>

```
INFO: Initializing the BPMN rules for linting (if needed)
INFO: ---------------------------------------------------
INFO: Installing the BPMN lint runner dependencies
INFO: ---------------------------------------------------
INFO: Plugins referenced by /app/.bpmnlintrc: [ @BP3/bpmnlint-plugin-bpmn-rules ]
INFO: All plugins are already installed.
INFO: Running the BPMN linter
INFO: ---------------------------------------------------
INFO:  - Linting diagram: integrationTestProcess.bpmn...
INFO: 
------------------------------------------------------------
LINT RESULTS | Files: 1 | Errors: 0 | Warnings: 2
INFO: JSON report saved to: /project/bpmn-lint-report.json
INFO: LINT REPORT:
 ℹ️ Info integrationTestProcess.bpmn › Event_0lqgajn: Event has a default id. Please provide a significant id! (@BP3/bpmn-rules/event-with-default-id)
 ℹ️ Info integrationTestProcess.bpmn › Process_ReviewRequest: Process has an empty name. Please provide a significant name! (@BP3/bpmn-rules/process-with-empty-name)

INFO: Initializing the DMN rules for linting (if needed)
INFO: ---------------------------------------------------
INFO: Installing the BPMN lint runner dependencies
INFO: ---------------------------------------------------
INFO: Plugins referenced by /app/.dmnlintrc: [  ]
INFO: All plugins are already installed.
INFO: Running the BPMN linter
INFO: ---------------------------------------------------
INFO:  - Linting diagram: integrationTestDecision.dmn...
INFO: 
------------------------------------------------------------
LINT RESULTS | Files: 1 | Errors: 0 | Warnings: 0
INFO: JSON report saved to: /project/dmn-lint-report.json
INFO: LINT REPORT:

 No issues found!

INFO: Linting completed successfully.
```

</details>

> [!NOTE]
> The run exits with a non-zero code only when **errors** are found. Warnings and info issues never fail the run.

 <br/>

## Run lint and get a report

A report file is written for each linter on every run. Use these environment variables to choose where it goes and its format:

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e BPMN_REPORT_FILEPATH=/project/reports/bpmn-report \
    -e DMN_REPORT_FILEPATH=/project/reports/dmn-report \
    -e REPORT_FORMAT=html \
        bp3global/camunda-lint lint
```

This writes `reports/bpmn-report.html` and `reports/dmn-report.html` in your project.

| Variable | Purpose | Default |
|---|---|---|
| `BPMN_REPORT_FILEPATH` | Where to write the BPMN report | `bpmn-lint-report` in the working directory |
| `DMN_REPORT_FILEPATH` | Where to write the DMN report | `dmn-lint-report` in the working directory |
| `REPORT_FORMAT` | `json`, `html` or `junit`. Applies to both reports | `json` |

### How the report filename is built

- **Container paths.** The paths are inside the container. To get the report on your machine, write it under the mounted folder (`/project`). A relative path is relative to the working directory.
- **The extension is added for you**: `.json`, `.html`, or `.xml` for `junit`. It's left off if the path already contains it.
- **`-bpmn` / `-dmn` is added** unless the path already contains `bpmn` / `dmn` (anywhere, including a folder name). So the two reports never overwrite each other, even if you give both variables the same value.
- **Missing folders are created.**

| Setting | Report written to |
|---|---|
| *(nothing set)*, `REPORT_FORMAT=json` | `/project/bpmn-lint-report.json`, `/project/dmn-lint-report.json` |
| `BPMN_REPORT_FILEPATH=/project/out`, `DMN_REPORT_FILEPATH=/project/out`, `REPORT_FORMAT=junit` | `/project/out-bpmn.xml`, `/project/out-dmn.xml` |
| `BPMN_REPORT_FILEPATH=/project/reports/bpmn-results.json` | `/project/reports/bpmn-results.json` |
| `DMN_REPORT_FILEPATH=reports/decisions` | `/project/reports/decisions-dmn.json` |

<details>
<summary>HTML example</summary>

<img width="932" height="606" alt="camunda-lint-html-output-example-2" src="https://github.com/user-attachments/assets/0d50c03c-aa71-4cb9-bb79-a57f3816345a" />

</details>


<details>
<summary>JSON example</summary>

```json
{
  "summary": {
    "totalFiles": 1,
    "totalIssues": 2,
    "totalErrors": 0
  },
  "issues": [
    {
      "file": "integrationTestProcess.bpmn",
      "rule": "@BP3/bpmn-rules/event-with-default-id",
      "id": "Event_0lqgajn",
      "message": "Event has a default id. Please provide a significant id!",
      "category": "info"
    },
    {
      "file": "integrationTestProcess.bpmn",
      "rule": "@BP3/bpmn-rules/process-with-empty-name",
      "id": "Process_ReviewRequest",
      "message": "Process has an empty name. Please provide a significant name!",
      "category": "info"
    }
  ]
}
```

</details>


<details>
<summary>JUNIT example</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuites tests="1" failures="0" errors="0" skipped="0">
  <testsuite name="bpmn-lint-report" time="0" tests="1" failures="0" errors="0" skipped="0">
    <testcase classname="/project/models/integrationTestProcess.bpmn" name="BPMN Linting"/>
  </testsuite>
</testsuites>
```

</details>

 <br/>

## Run lint without keeping report files

There is no setting to turn the report files off. If you only want the console output and the exit code, point the reports at a path inside the container that is **not** mounted, such as `/tmp`:

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e BPMN_REPORT_FILEPATH=/tmp/bpmn-lint-report \
    -e DMN_REPORT_FILEPATH=/tmp/dmn-lint-report \
        bp3global/camunda-lint lint
```

The reports are still written, but inside the container, and `--rm` deletes them when the container exits. Nothing is written to your project.

> [!NOTE]
> The console output and the exit code are unchanged. The run still fails (non-zero exit code) when errors are found, so this works in a CI/CD pipeline.

> [!TIP]
> In GitLab CI the job runs inside the `camunda-lint` container, which isn't removed at the end, but `/tmp` is still outside your project. Set the same variables in the job and the reports won't appear in your repository or job artifacts:
> ```yaml
> variables:
>   BPMN_REPORT_FILEPATH: /tmp/bpmn-lint-report
>   DMN_REPORT_FILEPATH: /tmp/dmn-lint-report
> ```

 <br/>

## Control the console output

| Variable | Values | Effect |
|---|---|---|
| `LOG_LEVEL` | `debug`, `info` (default), `warn`, `error` | `debug` adds detail such as the full config and command lines. `warn` and `error` show only warnings and errors: the `LINT RESULTS` summary and the issue list are hidden too, so a clean run prints nothing. |
| `CONSOLE_TABLE` | `false` | Hides the list of issues after the `LINT RESULTS` summary. The summary and the report file are unchanged. |

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e LOG_LEVEL=debug \
        bp3global/camunda-lint lint
```

> [!NOTE]
> With `CONSOLE_TABLE=false` the console currently prints `No issues found!` in place of the list, even when there are issues ([#154](https://github.com/BP3/camunda-lint/issues/154)). Use the summary counts or the report file to see the results.
