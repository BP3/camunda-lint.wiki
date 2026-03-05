## Run lint and see the output

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint lint
```

 <br/>

**Example output:** <br/><br/>
<img width="1080" height="500" alt="camunda-lint-output-example" src="https://github.com/user-attachments/assets/afc33afc-7522-4507-8d0a-600d875aa83a" />
</details>
<details>
<summary>Example output text:</summary>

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



</details>


<details>
<summary>JSON example</summary>



</details>


<details>
<summary>JUNIT example</summary>



</details>