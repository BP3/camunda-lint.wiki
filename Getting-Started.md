## Get help from the image

```sh
docker run -it --rm \
    bp3global/camunda-lint help
```


## Run lint on your project

Assuming your files are stored in a directory called `model`

```sh
docker run -it --rm --name lint \
    --mount type=bind,src=$PWD,dst=/project \
    -e PROJECT_DIR=/project \
        bp3global/camunda-lint lint
```
