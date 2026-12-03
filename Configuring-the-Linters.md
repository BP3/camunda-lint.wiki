## How to configure?

Add a lintrc file per linter at the top of the working directory (by default `/project`, the folder you mount):
```
/project
- .bpmnlintrc    => bpmnlint configuration
- .dmnlintrc     => dmnlint configuration
- ...
```

> [!IMPORTANT]
> If a configuration file is not found, `camunda-lint` falls back to the default configuration below, without reporting it. Configuration files in subfolders are ignored. See [Specifying Input](Specifying-Input).

## The default camunda-lint configuration

**BPMN**
```json
{
  "extends": [
    "bpmnlint:recommended",
    "plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended"
  ],
  "rules": {},
  "moddleExtensions": {
    "zeebe": "zeebe-bpmn-moddle/resources/zeebe.json"
  }
}
```

**DMN**
```json
{
  "extends": [
    "dmnlint:recommended"
  ],
  "rules": {}
}
```

> [!NOTE]
> Whether you use your own configuration file or the default, `camunda-lint` always sets `label-required` to `warn` (in `bpmnlint:recommended` it is `error`). To change that, set `label-required` in your own `rules`.

## The anatomy of the lintrc files

`extends`: the list of rulesets to be included <br/>
`rules`: a map of rule names and severities <br/>
`moddleExtensions`: extra element types for the parser, such as Camunda's Zeebe extension elements <br/>

 <br/>

### Rulesets in `extends`

There are two kinds of ruleset:

| Kind | Format | Examples |
|---|---|---|
| Built into the linter | `<linter>:<ruleset>` | `bpmnlint:recommended`, `dmnlint:recommended` |
| From a plugin package | `plugin:<package>/<ruleset>` | `plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended`, `plugin:camunda-compat/camunda-cloud-8-8` |

For plugins, the `bpmnlint-plugin-` / `dmnlint-plugin-` part of the package name is optional: `plugin:camunda-compat/...` and `plugin:bpmnlint-plugin-camunda-compat/...` refer to the same package.

These plugins are already in the image:
- `@BP3/bpmnlint-plugin-bpmn-rules` ([BP3's BPMN rules](https://github.com/BP3/bpmnlint-plugin-bpmn-rules/wiki))
- `bpmnlint-plugin-camunda-compat` ([Camunda's compatibility rules](https://github.com/camunda/bpmnlint-plugin-camunda-compat), see [Home](Home) for an example)
- `bp3-dynamic-rules` (used for [custom rules without a package](Using-custom-rules-without-creating-a-package-for-them))

Any other plugin in `extends` is installed with `npm install` when `camunda-lint` starts, so the run needs access to the npm registry. If the installation fails, the run stops with an error that names the plugin.

### Rule severities in `rules`

A rule override uses the rule name, prefixed with the plugin name for plugin rules. Core bpmnlint / dmnlint rules have no prefix:

```json
"rules": {
  "label-required": "off",
  "@BP3/bpmnlint-plugin-bpmn-rules/event-with-default-id": "info",
  "camunda-compat/called-element": "warn"
}
```

For plugin rules, both the full package name and the short name shown in reports work. Use one or the other; they do the same thing:

| Full package name | Short name (as shown in reports) |
|---|---|
| `"@BP3/bpmnlint-plugin-bpmn-rules/event-with-default-id": "info"` | `"@BP3/bpmn-rules/event-with-default-id": "info"` |

The severities can be one of the following:
- `off`
- `info`
- `warn`
- `error`

Only `error` makes the run fail. `warn` and `info` are reported, but the exit code is 0. See [Exit Codes](Exit-Codes).

A complete example:

```json
{
  "extends": [
    "bpmnlint:recommended",
    "plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended"
  ],
  "rules": {
    "@BP3/bpmnlint-plugin-bpmn-rules/event-with-default-id": "info"
  }
}
```

> [!TIP]
> When several rulesets in `extends` set the same rule, the later one wins, and anything in `rules` overrides them all.

### Moddle extensions in `moddleExtensions`

A moddle extension tells the parser about elements that aren't part of the BPMN or DMN standard. Camunda 8 models store most of their settings in Zeebe extension elements (`zeebe:calledElement`, `zeebe:taskDefinition`, `zeebe:ioMapping` and so on), and the camunda-compat rules need these parsed with their types to check them.

- **The Zeebe extension is always loaded for BPMN**, whether or not your `.bpmnlintrc` lists it, so you don't need `moddleExtensions` for Camunda 8 models. Any entries you add are loaded as well as Zeebe.
- **Each entry maps a prefix to a moddle descriptor** (a JSON file or a module that exports one):
  - a path starting with `.` is relative to the folder containing your `.bpmnlintrc` / `.dmnlintrc`, for example `"custom": "./descriptors/custom.json"`;
  - anything else is looked up as an npm module path among the packages in the image, for example `"zeebe": "zeebe-bpmn-moddle/resources/zeebe.json"`.
- **To turn the Zeebe extension off**, set it to `null`: `"moddleExtensions": { "zeebe": null }`.
- **If an extension can't be loaded, the run stops** with exit code 1 and an error that names it, for example:
  ```
  ERROR: Could not load moddle extension <custom> from /project/missing.json: Cannot find module '/project/missing.json'
  ```

> [!NOTE]
> Before 1.4.0, `moddleExtensions` was ignored and the Zeebe extension was never loaded. camunda-compat then reported correctly modelled elements as missing their extensions, for example `Element of type <bpmn:CallActivity> must have one extension element of type <zeebe:CalledElement> (camunda-compat/called-element)`, and rules that check Zeebe settings (such as `camunda-compat/variable-name`) never reported anything. If you turned rules off or down to `warn` to work around this, you can turn them back on. After upgrading you may also see findings that were missed before.
