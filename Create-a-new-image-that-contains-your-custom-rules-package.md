If your team has its own linting rules, you can build them into your own image, using `camunda-lint` as the base image. Every pipeline that uses your image then has the rules available, with no network access needed at lint time.

There are two ways to add the rules:

- **[Install a rules package](#option-1-install-a-rules-package-into-the-image)**: your rules are a bpmnlint plugin, published to an npm registry (or packed as a `.tgz`).
- **[Copy rule files](#option-2-copy-rule-files-into-the-image)**: your rules are plain `.js` files, with no package.

> [!IMPORTANT]
> **The image can contain the rules, but not the configuration that turns them on.** camunda-lint only reads `.bpmnlintrc` / `.dmnlintrc` from the root of the project being linted ([Specifying Input](Specifying-Input)). So each project still needs its own rc file to enable your rules and set their severity. An rc file copied into the image is ignored or overwritten. Supporting a config built into the image is tracked in [#177](https://github.com/BP3/camunda-lint/issues/177).

## Option 1: Install a rules package into the image

### Dockerfile

```dockerfile
FROM bp3global/camunda-lint:1.4.0

# Install into /app, which is where camunda-lint looks for plugins
RUN cd /app && npm install --no-audit --no-fund bpmnlint-plugin-my-rules@1.0.0
```

- Pin the base image to a release rather than `latest`, so a new camunda-lint release doesn't change your image without a rebuild you chose. See [Image Tags and Platforms](Image-Tags-and-Platforms).
- Run `npm install` in `/app`. Don't add `--no-save`: if a project's rc file later needs a plugin that isn't in the image, camunda-lint installs it at lint time, and npm can then remove packages that aren't recorded in `/app/package.json`.
- To install from a file instead of a registry, `COPY` the `.tgz` produced by `npm pack` into the image and `npm install` that path.
- For a package on a private registry, give `npm install` the registry's credentials at build time. Use a [build secret](https://docs.docker.com/build/building/secrets/) so the token doesn't end up in an image layer.

### Configuration in each project

The project's `.bpmnlintrc` (at the project root) refers to the package's ruleset:

```json
{
  "extends": ["bpmnlint:recommended", "plugin:my-rules/recommended"]
}
```

The plugin is already installed, so camunda-lint logs `All plugins are already installed.` and doesn't run `npm install`. This works with no network access.

## Option 2: Copy rule files into the image

Each rule is a `.js` file. Every file in `/app/bp3-dynamic-rules/rules/` becomes a rule of the built-in `bp3-dynamic-rules` plugin, named after the file: `task-name-required.js` becomes `bp3-dynamic-rules/task-name-required`.

### Repository for the image

```
my-camunda-lint-image/
├── rules/
│   └── task-name-required.js
└── Dockerfile
```

### Custom rule

A rule follows the [bpmnlint rule format](https://github.com/bpmn-io/bpmnlint#writing-rules). `rules/task-name-required.js`:

```js
const { is } = require('bpmnlint-utils');

module.exports = function () {
  function check(node, reporter) {
    if (is(node, 'bpmn:Task') && !node.name) {
      reporter.report(node.id, 'All tasks should have a name.');
    }
  }

  return { check };
};
```

### Dockerfile

```dockerfile
FROM bp3global/camunda-lint:1.4.0

COPY --chown=bp3user:bp3 rules/ /app/bp3-dynamic-rules/rules/
```

- `--chown` matters: camunda-lint runs as `bp3user` and must be able to manage this folder.
- If your rules need npm packages beyond `bpmnlint-utils`, install them in `/app` as in Option 1.

### Configuration in each project

**Without an rc file in the project, your rules still run, but only as warnings.** To make a rule fail the run, set its severity in the project's `.bpmnlintrc` (at the project root):

```json
{
  "extends": "bpmnlint:recommended",
  "rules": {
    "bp3-dynamic-rules/task-name-required": "error"
  }
}
```

You don't need to add `plugin:bp3-dynamic-rules/all` to `extends`; camunda-lint always includes it.

> [!WARNING]
> Don't combine built-in rule files with `BPMN_RULES_PATH` / `DMN_RULES_PATH` ([Using custom rules without creating a package for them](Using-custom-rules-without-creating-a-package-for-them)). Those variables **replace** the contents of `/app/bp3-dynamic-rules/rules/`, so the rules in the image disappear. A project rc that refers to one of them then fails with `cannot resolve rule <...> from <bpmnlint-plugin-bp3-dynamic-rules>`. Making the two work together is tracked in [#178](https://github.com/BP3/camunda-lint/issues/178).

> [!NOTE]
> The rules folder is shared by both linters. In `lint` mode, rules in it run against DMN files as well as BPMN, so check the element type (as `is(node, 'bpmn:Task')` does above) rather than reporting on every node.

## Build the image

In the folder containing the `Dockerfile`:

```shell
docker build -t my-camunda-lint .
```

## Run the linter

Run your image the same way as `camunda-lint` ([Getting Started](Getting-Started)), from the root of the project to lint:

```shell
docker run --rm \
  --mount type=bind,src="$PWD",dst=/project \
  my-camunda-lint lint
```

The project here contains `.bpmnlintrc` (from Option 2) and a model with a task that has no name:

```
my-project/
├── .bpmnlintrc
└── models/
    └── order.bpmn
```

```console
$ docker run --rm --mount type=bind,src="$PWD",dst=/project my-camunda-lint bpmnlint
INFO: Initializing the BPMN rules for linting (if needed)
INFO: ---------------------------------------------------
INFO: Installing the BPMN lint runner dependencies
INFO: ---------------------------------------------------
INFO: Plugins referenced by /project/.bpmnlintrc: [  ]
INFO: All plugins are already installed.
INFO: Running the BPMN linter
INFO: ---------------------------------------------------
INFO:  - Linting diagram: order.bpmn...
INFO:
------------------------------------------------------------
LINT RESULTS | Files: 1 | Errors: 1 | Warnings: 2
INFO: JSON report saved to: /project/bpmn-lint-report.json
ERROR: Found 1 error(s):
 ❌ Error order.bpmn › Task_check: All tasks should have a name. (bp3-dynamic-rules/task-name-required)
```

The run exits with code 1 because there is an error. Warnings never fail a run.
