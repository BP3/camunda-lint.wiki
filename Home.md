This project packages the [bpmnlint](https://github.com/bpmn-io/bpmnlint) and
[dmnlint](https://github.com/bpmn-io/dmnlint) tools into a docker image that can be
easily leveraged in a CI/CD pipeline.

Additionally it includes the rules that Camunda uses with their Web Modeler - their so-called [Compatibility Rules](). 
It also includes BP3's BPMN rules, [`bpmnlint-plugin-bpmn-rules`]().

First we describe how to `lint` your project using this image. But, obviously, the real power of the linter
comes from being able to develop your own rules and we will describe how to achieve that below

- [Getting Started](Getting-Started)
- [Running camunda-lint](Using-Camunda-Lint)
- Which rules are bundled in camunda-lint
- Using .bpmnlintrc to control which rules are applied
- Extending camunda-lint by writing your own rules

