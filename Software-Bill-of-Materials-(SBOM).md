This project generates a Software Bill of Materials (SBOM) to provide a comprehensive inventory of all software components, libraries, and dependencies. This is critical for security analysis, compliance, and understanding our software supply chain.
We use the CycloneDX standard, a lightweight and modern SBOM specification.

The recommended use of this capability is as below:
```shell
docker run -it --rm \
    --mount type=bind,src=${HOME}/output-files,dst=/output-files \
    --env SBOM_REPORT_PATH=/output-files \
        bp3global/camunda-lint sbom
```

This will output the file under `/output-files/camunda-lint-sbom.json`.



With that said, here's an alternative example for camunda-lint-sbom in XML:
```shell
docker run -it --rm \
    --mount type=bind,src=${HOME}/output-files,dst=/output-files \
    --env SBOM_REPORT_PATH=/output-files \
    --env SBOM_REPORT_FORMAT=XML \
        bp3global/camunda-lint sbom
```