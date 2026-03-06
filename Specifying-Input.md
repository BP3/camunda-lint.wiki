## Run lint on your project

 <br/>

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint lint
```

 <br/>

> [!IMPORTANT]
> ### The inputs:
> - `--mount type=bind,src=$PWD,dst=/project` <br/>
> - `-e PROJECT_PATH=/project` <br/>

 <br/> 

> [!TIP]
> ### Input 1: Mount local files <br/>
> `--mount type=bind,src=$PWD,dst=/project` binds `$PWD` to the `/project` directory in the container <br/>
> Can easily be changed, e.g.: `--mount type=bind,src=</path/to/files>,dst=/project` <br/>

 <br/> 

> [!TIP]
> ### Input 2: The path with the project files <br/>
> `-e PROJECT_PATH=/project` tells the linters where to find the models and configurations <br/>

 <br/>

<details>
<summary>OPTION: use BPMN_PATH and DMN_PATH instead</summary>

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e BPMN_PATH=/project \
    -e DMN_PATH=/project \
        ghcr.io/bp3/camunda-lint lint
```

</details>

 <br/>

> [!NOTE]
> ### Inside the container:
> 
> ```
> /project       => PROJECT_PATH
> - .bpmnlintrc  => the bpmn linter json configuration
> - .dmnlintrc   => the dmn linter json configuration
> + models
>   - ReviewRequest.bpmn
>   - ScoreRequest.dmn
>   - ...
> ```

 <br/>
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

> [!NOTE]
> ### Inside the container:
> 
> ```
> /bpmnProject
> - .bpmnlintrc
> - ReviewRequest.bpmn
> - ...
> /dmnProject
> - .dmnlintrc
> - ScoreRequest.dmn
> - ...
> ```

 <br/>
 <br/>

## Run only bpmnlint

 <br/>

```shell
# can use either PROJECT_PATH or BPMN_PATH
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint bpmnlint
```

<details>
<summary>OPTION: use BPMN_PATH instead</summary>

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e BPMN_PATH=/project \
        ghcr.io/bp3/camunda-lint bpmnlint
```

</details>

 <br/>

> [!NOTE]
> ### Inside the container:
> 
> ```
> /project
> - .bpmnlintrc
> - ReviewRequest.bpmn
> - ...
> ```

 <br/>
 <br/>

## Run only dmnlint

 <br/>

```shell
# can use either PROJECT_PATH or DMN_PATH
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_PATH=/project \
        ghcr.io/bp3/camunda-lint dmnlint
```

<details>
<summary>OPTION: use DMN_PATH instead</summary>

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
    -e DMN_PATH=/project \
        ghcr.io/bp3/camunda-lint dmnlint
```

</details>

 <br/>

> [!NOTE]
> ### Inside the container:
> 
> ```
> /project
> - .dmnlintrc
> - ScoreRequest.dmn
> - ...
> ```
