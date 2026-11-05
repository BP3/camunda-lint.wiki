## Get help from the image

```sh
docker run -it --rm \
    bp3global/camunda-lint help
```


## Run lint on your project

Assuming your files are stored in a directory called `model`. <br/>
`camunda-lint` will find them anywhere under `/project`.

```sh
docker run -it --rm \
    --mount type=bind,src=$PWD,dst=/project -w /project \
        bp3global/camunda-lint lint
```
