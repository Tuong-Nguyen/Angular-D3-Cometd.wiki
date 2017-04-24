# Introduction
The Swagger specification defines a set of files required to describe such an API. These files can then be used by the Swagger-UI project to display the API and [Swagger Codegen](https://github.com/Tuong-Nguyen/Angular-D3-Cometd/wiki/Swagger-Codegen) to generate clients in various languages. Additional utilities can also take advantage of the resulting files, such as testing tools.

# Specification
## Format
We can define a Swagger specification document by `JSON` or `YAML`

## Swagger Object
* `swagger`: **Required**. Specifies the Swagger Specification version being used. It can be used by the Swagger UI and other clients to interpret the API listing. The value MUST be "2.0".
* `host`: The host (name or ip) serving the API. This MUST be the host only and does not include the scheme nor sub-paths. It MAY include a port. The host does not support path templating.
Ex:
```yaml
host: '11.11.254.102:8082'
```
* `basePath`: The base path on which the API is served, which is relative to the `host`
Ex: If the API place in root of host
```yaml
basePath: /
```
* `schemes`: The transfer protocol of the API. Values MUST be from the list: "http", "https", "ws", "wss". 
* `paths`: **Required**. The available paths and operations for the API.
* `definitions`: An object to hold data types produced and consumed by operations.
* `tags`: A list of tags used by the specification with additional metadata.