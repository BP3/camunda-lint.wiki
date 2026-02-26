There are 3 methods to add your own rules to the linter:

1. Ad-hoc rules (javascript files)
2. Create a custom bpmn/dmn lint plugin
3. Publish a bpmn/dmn lint plugin (npm package)<br/>
3.1. Add your npm package to the corresponding lintrc

 <br/>
 <br/>

## Ad-hoc rules (javascript files) + Create a custom bpmn/dmn lint plugin

(1) and (2) are essentially handled in the same way by camunda-lint.
Looking at the sample project structure, notice the __`lint`__ directory:
```
+ my-process-project
  + .bpmnlintrc
  + .dmnlintrc
  + model
    + process.bpmn
    + rules.dmn
  + lint
    + bpmn
      + tasksWithoutUsers.js
    + dmn
      + unresolvedExpressions.js
    + output
  + spec
    + bpmn.feature
    + dmn.feature
```

The assumption is that those files will represent ad-hoc rules to be included in the linting process.
To include them, it's as simple as adding the `BPMN_RULES_PATH` and `DMN_RULES_PATH`:
```shell
docker run -it --rm \
  --mount type=bind,src=<my-process-project>,dst=/project \
  -e PROJECT_PATH=/project \
  -e BPMN_RULES_PATH=/project/lint/bpmn \
  -e DMN_RULES_PATH=/project/lint/dmn \
  ghcr.io/bp3/camunda-lint lint
```

The same way those are javascript files, each rules directory also hold a `package.json`. 

When a `package.json` is present next to the ad-hoc rule files, camunda-lint will inspect it for additional  dependencies assuming that the rules will require those to run.

In the end, adding rule files and a `package.json` will in fact include the rules and their dependencies when running the linter.

Putting these together is effectively akin to using the rules path to embed a custom plugin.

 <br/>
 <br/>

## Publish a bpmnlint plugin (npm package)

We recommend that you build your rules into an `npm` package and that you publish it to a suitable registry
(e.g. [npmjs.org](npmjs.org))

1. Follow the documentation here to create your own rule(s) package(s)
2. Publish your rules
3. Add these rules into your `.bpmnlintrc` or `.dmnlintrc` file

<br/>
<br/>

### Create your rule project

The following command creates a new rule project `my-plugin` using the `bpmn-plugin` template provided by Camunda
(see [bpmn-plugin](https://github.com/nikku/create-bpmnlint-plugin))
```shell
npm init --scope=@BP3 bpmnlint-plugin my-plugin
cd my-plugin
```

<br/>
<br/>

### Publish your rule project

```shell
# might require an .npmrc file
npm publish --access public
# pushed into npmjs.org
```

See below the `.npmrc` file for the `@BP3` scope, that assumes the environment variable `GITHUB_TOKEN`:
```shell
@BP3:registry=https://npm.pkg.github.com
# This line is required for the github registry as no action is allowed without authentication
# NOTE: This assumes an environment variable with the token value, however it can be the token value in its place
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

Using the token value directly:
```shell
@BP3:registry=https://npm.pkg.github.com
# This line is required for the github registry as no action is allowed without authentication
# NOTE: This assumes an environment variable with the token value, however it can be the token value in its place
//npm.pkg.github.com/:_authToken=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

<br/>
<br/>

## Add your npm package to the corresponding lintrc

Adding npm hosted rules package/s to the lintrc file will automatically include them when running the linter.

The full npm name for our package is `@BP3/bpmnlint-plugin-my-plugin` (or `@BP3/bpmnlint-plugin-my-plugin@^0.0.1` if we include the specific version).

Adding a package to the lintrc file requires `plugin` as a prefix and a ruleset, typically `/recommended`, `strict` or `/all` are used as rulesets, but this can vary.

The typical custom rule package specification is thus
```shell
# .bpmnlintrc
{
  "extends": [
    "bpmnlint:recommended", 
    "plugin:@BP3/bpmnlint-plugin-my_plugin/recommended"
  ],
  "rules": {}
}
```

<br/>

or if you want to specify a specific version

```shell
# .bpmnlintrc
{
  "extends": [
    "bpmnlint:recommended", 
    "plugin:@BP3/bpmnlint-plugin-my_plugin@^0.0.1/recommended"
  ],
  "rules": {}
}
```

<br/>

You must also use the plugin name in the `rules` section if you have one

```shell
# .bpmnlintrc
{
  "extends": [
    "bpmnlint:recommended", 
    "plugin:@BP3/bpmnlint-plugin-my_plugin/recommended"
  ],
  "rules": {
    "@BP3/my_plugin/my-custom-rule":"off"
  }
}
```

<br/>
<br/>

## Using an alternative registry for your package

If your packages are not in the npmjs.org registry, or are there and private, you will need to add an `.npmrc` file with details of where to find your packages and/or auth details.

This is what the `.npmrc` file looks like to use the github registry for the `@BP3` scope:
```shell
@BP3:registry=https://npm.pkg.github.com
# This line is required for the github registry as no action is allowed without authentication
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

**NOTE:** `GITHUB_TOKEN` is expected to be set as an environment variable.