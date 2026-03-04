## Run lint on your project

 <br/>

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint lint
```

 <br/>


Two elements define the input location:
- `--mount type=bind,src=$PWD,dst=/project` <br/>
=> binds `$PWD` to the `/project` directory inside the container <br/>
- `-e PROJECT_PATH=/project` <br/>
=> sets the base directory where to find models and configurations for the linters <br/>

 <br/>

What is expected inside `/project`:
- `.bpmnlintrc` => the bpmn linter json configuration
- `.dmnlintrc` => the dmn linter json configuration
- `models` => the bpmn and dmn files to be linted

 <br/>

```
/project
--- .bpmnlintrc
--- .dmnlintrc
+-- models
  +-- ReviewRequest.bpmn
  +-- ScoreRequest.dmn
  +-- ...
```

To change the source path is as simple as replacing the `$PWD` with the desired path:
`--mount type=bind,src=/path/to/project/files,dst=/project`
 <br/>
It is also possible to have separate directories for bpmn and dmn: <br/>

**Assumption:**
```
/bpmnProject
--- .bpmnlintrc
--- ReviewRequest.bpmn
--- ...
/dmnProject
--- .dmnlintrc
--- ScoreRequest.dmn
--- ...
```

Command:
```shell
docker run -it --rm \
    --mount type=bind,src=$PWD/bpmn,dst=/bpmnProject \
    --mount type=bind,src=$PWD/dmn,dst=/dmnProject \
    -e BPMN_PATH=/bpmnProject \
    -e DMN_PATH=/dmnProject \
        ghcr.io/bp3/camunda-lint lint
```

## Run only bpmnlint
Assumption:
```
/project
--- .bpmnlintrc
--- ReviewRequest.bpmn
--- ...
```

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint bpmnlint
```

or:
```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e BPMN_PATH=/project \
        ghcr.io/bp3/camunda-lint bpmnlint
```

## Run only dmnlint
Assumption:
```
/project
--- .dmnlintrc
--- ScoreRequest.dmn
--- ...
```

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint bpmnlint
```

or:
```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e DMN_PATH=/project \
        ghcr.io/bp3/camunda-lint bpmnlint
```
