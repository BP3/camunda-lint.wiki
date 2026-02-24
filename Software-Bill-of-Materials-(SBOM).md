This project generates a Software Bill of Materials (SBOM) to provide a comprehensive inventory of all software components, libraries, and dependencies. This is critical for security analysis, compliance, and understanding our software supply chain.
We use the CycloneDX standard, a lightweight and modern SBOM specification.

The recommended use of this capability is as below:
```shell
docker run -it --rm ghcr.io/bp3/camunda-lint sbom
```

This will output the SBOM content in json format.
