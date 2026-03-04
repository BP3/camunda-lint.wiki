## Run lint on your project

 <br/>

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint lint
```

 <br/>


**The inputs:**
- `--mount type=bind,src=$PWD,dst=/project` <br/>
=> binds `$PWD` to the `/project` directory inside the container <br/>
Can easily be changed, for example: <br/> 
`--mount type=bind,src=/path/to/project/files,dst=/project` <br/>

- `-e PROJECT_PATH=/project` <br/>
=> sets the base directory where to find models and configurations for the linters <br/>

 <br/>

**Inside `/project`:**

```
/project
- .bpmnlintrc  => the bpmn linter json configuration
- .dmnlintrc   => the dmn linter json configuration
+ models
  - ReviewRequest.bpmn
  - ScoreRequest.dmn
  - ...
```

 <br/>

## Run lint and separate bpmn and dmn

<br/>

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD/bpmn,dst=/bpmnProject \
    --mount type=bind,src=$PWD/dmn,dst=/dmnProject \
    -e BPMN_PATH=/bpmnProject \
    -e DMN_PATH=/dmnProject \
        ghcr.io/bp3/camunda-lint lint
```

**Inside the container:**
```
/bpmnProject
- .bpmnlintrc
- ReviewRequest.bpmn
- ...
/dmnProject
- .dmnlintrc
- ScoreRequest.dmn
- ...
```


## Run only bpmnlint

 <br/>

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

 <br/>

**Inside the container:**

```
/project
- .bpmnlintrc
- ReviewRequest.bpmn
- ...
```

 <br/>

## Run only dmnlint

 <br/>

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

 <br/>

**Inside the container:**
```
/project
- .dmnlintrc
- ScoreRequest.dmn
- ...
```

