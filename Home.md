This project packages the [bpmnlint](https://github.com/bpmn-io/bpmnlint) and
[dmnlint](https://github.com/bpmn-io/dmnlint) tools into a docker image that can be
easily leveraged in a CI/CD pipeline.

Additionally it includes the rules that Camunda uses with their Web Modeler - their so-called [Compatibility Rules](/camunda/bpmnlint-plugin-camunda-compat). 
It also includes BP3's BPMN rules, [`bpmnlint-plugin-bpmn-rules`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki).

> [!IMPORTANT]
> Docker Hub is the official source of released versions of `camunda-lint`: [`bp3global/camunda-lint`](https://hub.docker.com/r/bp3global/camunda-lint).
> All examples in this wiki use that image name, e.g. `docker pull bp3global/camunda-lint:latest`.

First we describe how to `lint` your project using this image. But, obviously, the real power of the linter
comes from being able to develop your own rules and we will describe how to achieve that below


Site Map

- [Getting Started](Getting-Started)
- [Specifying Input](Specifying-Input)
- [Generating Output](Generating-Output)
- [Configuring the linters](Configuring-the-Linters)
- Expansion
  - [Create a new image that contains your custom rules package](Create-a-new-image-that-contains-your-custom-rules-package)
  - [Using your custom rules package with the `camunda-lint` base image](Using-your-custom-rules-package-with-the-camunda‐lint-base-image)
  - [Using custom rules without creating a package for them](Using-custom-rules-without-creating-a-package-for-them)

