This project packages the [bpmnlint](https://github.com/bpmn-io/bpmnlint) and
[dmnlint](https://github.com/bpmn-io/dmnlint) tools into a docker image that can be
easily leveraged in a CI/CD pipeline.

The image also contains two BPMN rule plugins:
- BP3's BPMN rules, [`@BP3/bpmnlint-plugin-bpmn-rules`](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki). These are on by default.
- The rules that Camunda uses in their Web Modeler, their so-called [Compatibility Rules](https://github.com/camunda/bpmnlint-plugin-camunda-compat) (`bpmnlint-plugin-camunda-compat`). These are installed but **not** on by default, because the right ruleset depends on the Camunda version you deploy to.

To turn on the compatibility rules, add the ruleset for your Camunda version to the `extends` in your `.bpmnlintrc`, e.g. for Camunda 8.8:

```json
{
  "extends": [
    "bpmnlint:recommended",
    "plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended",
    "plugin:camunda-compat/camunda-cloud-8-8"
  ]
}
```

The Zeebe extension elements that these rules check are always loaded, so you don't need `moddleExtensions` for them (from 1.4.0; see [Moddle extensions](Configuring-the-Linters#moddle-extensions-in-moddleextensions)).

The image includes rulesets for Camunda 8.0 to 8.11 (`camunda-cloud-8-0` ... `camunda-cloud-8-11`) and Camunda 7.19 to 7.24 (`camunda-platform-7-19` ... `camunda-platform-7-24`). See [Configuring the linters](Configuring-the-Linters) for more about rulesets and rule severities.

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
- Reference
  - [Image Tags and Platforms](Image-Tags-and-Platforms)
  - [Exit Codes](Exit-Codes)

