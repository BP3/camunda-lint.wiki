## Run lint and see the output

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        bp3global/camunda-lint lint
```

 <br/>

**Example output:** <br/><br/>
<img width="932" height="628" alt="camunda-lint-console-output-example-2" src="https://github.com/user-attachments/assets/b2477c82-1e81-47b4-9221-4fcf036fec03" />

</details>
<details>
<summary>Example output text:</summary>

```
INFO: Initializing the BPMN rules for linting (if needed)
INFO: ---------------------------------------------------
INFO: Installing the BPMN lint runner dependencies
INFO: ---------------------------------------------------
INFO: Installing plugins referenced by /app/.bpmnlintrc: [ @BP3/bpmnlint-plugin-bpmn-rules ]
INFO: Plugins installed successfully.
INFO: Running the BPMN linter
INFO: ---------------------------------------------------
INFO:  - Linting diagram: integrationTestProcess.bpmn...
INFO: 
------------------------------------------------------------
LINT RESULTS | Files: 1 | Errors: 0 | Warnings: 2
INFO: HTML report saved to: /project/bpmn-lint-report.html
INFO: LINT REPORT:
 ℹ️ Info integrationTestProcess.bpmn › Event_0lqgajn: Event has a default id. Please provide a significant id! (@BP3/bpmn-rules/event-with-default-id)
 ℹ️ Info integrationTestProcess.bpmn › Process_ReviewRequest: Process has a empty name. Please provide a significant name! (@BP3/bpmn-rules/process-with-empty-name)

INFO: Initializing the DMN rules for linting (if needed)
INFO: ---------------------------------------------------
INFO: Installing the BPMN lint runner dependencies
INFO: ---------------------------------------------------
INFO: Installing plugins referenced by /app/.dmnlintrc: [  ]
INFO: Plugins installed successfully.
INFO: Running the BPMN linter
INFO: ---------------------------------------------------
INFO:  - Linting diagram: integrationTestDecision.dmn...
INFO:
------------------------------------------------------------
LINT RESULTS | Files: 1 | Errors: 0 | Warnings: 0
INFO: HTML report saved to: /app/lint-report-dmn.html
INFO: LINT REPORT:

 No issues found!

INFO: Linting completed successfully.
```

</details>

 <br/>

## Run lint and get a report

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
    -e BPMN_REPORT_PATH=/project/bmpn-report.json \
    -e DMN_REPORT_PATH=/project/dmn-report.json \
    -e REPORT_FORMAT=json \
        bp3global/camunda-lint lint
```

> [!IMPORTANT]
> BPMN_REPORT_PATH and DMN_REPORT_PATH must:
> - Have distinct file names
> - Use container paths

 <br/>

> [!NOTE]
> Available report formats:
> - html
> - json (default)
> - junit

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
      "message": "Process has a empty name. Please provide a significant name!",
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

Every run writes a report file for each linter. There is no setting to turn this off. By default the files are written to the project directory, as `bpmn-lint-report.<format>` and `dmn-lint-report.<format>`.

If you only want the console output and the exit code, point the reports at a path inside the container that is **not** mounted, such as `/tmp`:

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
