# Build the Docker Container

In the `cloud` folder
* First `./compile_env.sh` would build the `vearch/vearch_env` image based on `centos:7` that is set up to compile the code
* The `./compile.sh` would compile the source code into binaries. Results are in the `/vearch/build` folder
  * bin
  * lib
* Finally `./build.sh` would generate the `vearch/vearch` image

My own images are available at https://hub.docker.com/repository/docker/jinzishuai/vearch

## Official Docker Image Repos

* [vearch/vearch_env](https://hub.docker.com/r/vearch/vearch_env): Build container
* [vearch/vearch](https://hub.docker.com/r/vearch/vearch): Main container

# Usage

* [[Using containers vearch:3.2.6 and plugin:latest manually]]
* [[Using containers vearch:3.2.5 and plugin locally]]: it works
* [[vearch-plugin API example]]