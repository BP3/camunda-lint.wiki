## How to configure?

Add a `lintrc` file per linter on the mapped directory:
```
/project
- .bpmnlintrc    => bpmnlint configuration
- .dmnlintrc     => dmnlint configuration
- ...
```

> [!IMPORTANT]
> If a configuration file is not provided, camunda-lint will fallback to default configurations.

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
    "zeebe": "zeebe-bpmn-moddle/resources/zeebe.json",
  }
}
```

**DMN**
```json
{
  "extends": [
    "dmnlint:recommended"
  ],
  "rules": {},
}
```

## The anatomy of the `lintrc` files

`extends`: the list of rulesets to be included <br/>
`rules`: a map of rule names and severities <br/>
`moddleExtensions`: additional packages required to run the rulesets <br/>

 <br/>

> [!TIP]
> The linter rulesets don't have the `plugin:` prefix. <br/>
> Plugins are additional packages that need to be installed before running the linter. <br/>
> **camunda-lint** attempts to install all plugins in the configuration files <br/>

> [!TIP]
> The rule overrides should have the plugin name/alias and rule name, e.g.: <br/>
> - **@BP3/bpmnlint-plugin-bpmn-rules**/event-with-default-id <br/>
> 
> The severities can be one of the following: <br/>
> - off
> - info
> - warn
> - error
> 
> Overriding a rule severity looks like: <br/>
> 
> ```json
> {
>   "extends": [
>     "bpmnlint:recommended", 
>     "plugin:@BP3/bpmnlint-plugin-bpmn-rules/recommended"
>   ],
>   "rules": {
>     "@BP3/bpmnlint-plugin-bpmn-rules/event-with-default-id": "info"
>   },
>   "moddleExtensions": {
>     "zeebe": "zeebe-bpmn-moddle/resources/zeebe.json",
>   }
> }
> ```