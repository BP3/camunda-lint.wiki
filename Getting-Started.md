## Get help from the image

```sh
docker run -it --rm \
    bp3global/camunda-lint help
```


## Run lint on your project

From the root folder of your project, run:

```sh
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project \
        bp3global/camunda-lint lint
```

This mounts your project at `/project`, which is where `camunda-lint` looks by default. It lints every `.bpmn` and `.dmn` file it finds there, including in subfolders such as `model/`, and reads `.bpmnlintrc` / `.dmnlintrc` from the top of the folder.

If you mount your project somewhere else, add `-w` with the same path as `dst`, e.g. `-w /models`. See [Specifying Input](Specifying-Input).
