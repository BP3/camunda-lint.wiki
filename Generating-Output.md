## Run lint and see the output

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint lint
```

 <br/>

**Example output:** <br/><br/>
<img width="1150" height="575" alt="camunda-lint-console-output-example" src="https://github.com/user-attachments/assets/4b145293-d3f7-4228-a472-905058562ec0" />

</details>
<details>
<summary>Example output text:</summary>
<img width="1150" height="530" alt="camunda-lint-console-output-example" src="https://github.com/user-attachments/assets/cd6d63c9-a275-4a76-8751-268ae4a6f9a5" />

```shell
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
INFO: JSON report saved to: /app/bpmn-lint-report.json
INFO: LINT REPORT (Warnings):
 ⚠️ Warning integrationTestProcess.bpmn › Event_0lqgajn: Event has a default id. Please provide a significant id! (@BP3/bpmn-rules/event-with-default-id)
 ⚠️ Warning integrationTestProcess.bpmn › Process_ReviewRequest: Process has a empty name. Please provide a significant name! (@BP3/bpmn-rules/process-with-empty-name)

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
INFO: JSON report saved to: /app/dmn-lint-report.json
INFO: LINT REPORT (Warnings):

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
        ghcr.io/bp3/camunda-lint lint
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
    "totalErrors": 0,
    "totalWarnings": 2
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