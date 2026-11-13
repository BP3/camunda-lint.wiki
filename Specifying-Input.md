## Run lint on your project

`camunda-lint` lints the container's **working directory**, which is `/project` by default. Mount your project there:

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
        bp3global/camunda-lint lint
```

`--mount type=bind,src=$PWD,dst=/project` binds the current directory to `/project` in the container. To lint another folder, change `src`, e.g. `--mount type=bind,src=</path/to/files>,dst=/project`.

 <br/>

> [!NOTE]
> ### Inside the container:
>
> ```
> /project            => the working directory
> - .bpmnlintrc       => the bpmn linter json configuration (optional)
> - .dmnlintrc        => the dmn linter json configuration (optional)
> + models
>   - ReviewRequest.bpmn
>   - ScoreRequest.dmn
>   - ...
> ```

 <br/>

### How the input is found

- **Models** are found recursively: every `**/*.bpmn` and `**/*.dmn` file under the working directory, in any subfolder.
- **Configuration**: `.bpmnlintrc` and `.dmnlintrc` are read only from the top of the working directory, not from subfolders. If one is missing, the built-in default configuration for that linter is used. See [Configuring the linters](Configuring-the-Linters).

> [!WARNING]
> If no models are found, `camunda-lint` logs a warning, still prints `Linting completed successfully.` and exits with code 0:
> ```
> WARN: No files found matching the pattern: "/project/**/*.bpmn"
> WARN: No files found to lint.
> INFO: Linting completed successfully.
> ```
> In a CI/CD pipeline this looks like a pass. If you see this warning, check your mount and working directory.

 <br/>

> [!IMPORTANT]
> `PROJECT_PATH`, `BPMN_PATH` and `DMN_PATH` are no longer supported and are ignored. Remove them from your commands and pipelines, and use the mount and working directory instead.

 <br/>
 <br/>

## Mount your project somewhere other than `/project`

If you mount your project at a different path, use `-w` to make that path the working directory:

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/models \
    -w /models \
        bp3global/camunda-lint lint
```

Without `-w`, `camunda-lint` lints `/project`, finds nothing, and exits 0 (see the warning above).

 <br/>
 <br/>

## Run only bpmnlint

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
        bp3global/camunda-lint bpmnlint
```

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

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
        bp3global/camunda-lint dmnlint
```

> [!NOTE]
> ### Inside the container:
>
> ```
> /project
> - .dmnlintrc
> - ScoreRequest.dmn
> - ...
> ```

 <br/>
 <br/>

## BPMN and DMN in separate folders

If your BPMN and DMN models live in separate folders, each with its own configuration, run `bpmnlint` and `dmnlint` as two separate commands. Mount each folder and make it the working directory with `-w`:

```shell
docker run -it --rm \
    --mount type=bind,src=$PWD/bpmn,dst=/project \
        bp3global/camunda-lint bpmnlint

docker run -it --rm \
    --mount type=bind,src=$PWD/dmn,dst=/project \
        bp3global/camunda-lint dmnlint
```

Mounting each folder at `/project` means you don't need `-w`. If you mount them elsewhere, add `-w` with the same path as `dst`.

> [!NOTE]
> ### Inside the container (one run each):
>
> ```
> bpmnlint run:           dmnlint run:
> /project                /project
> - .bpmnlintrc           - .dmnlintrc
> - ReviewRequest.bpmn    - ScoreRequest.dmn
> - ...                   - ...
> ```

> [!TIP]
> If the two folders share a parent folder, you can also mount the parent at `/project` and run `lint` once. Both linters search all subfolders. The configuration files must then be in the parent folder.
