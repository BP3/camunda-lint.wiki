This project packages the [bpmnlint](https://github.com/bpmn-io/bpmnlint) and
[dmnlint](https://github.com/bpmn-io/dmnlint) tools into a docker image that can be
easily leveraged in a CI/CD pipeline.

First we describe how to use the OOTB rules from Camunda. But, obviously, the real power of the linter
comes from being able to develop your own rules and we will describe those below

- [Running camunda-lint](https://github.com/BP3/camunda-lint/wiki/Using-Camunda-Lint)
- Which rules are bundled in camunda-lint
- Using .bpmnlintrc to control which rules are applied
- Extending camunda-lint by writing your own rules

