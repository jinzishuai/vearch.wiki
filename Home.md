# Build the Docker Container

In the `cloud` folder
* First `./compile_env.sh` would build the `vearch/vearch_env` image based on `centos:7` that is set up to compile the code
* The `./compile.sh` would compile the source code into binaries. Results are in the `/vearch/build` folder
  * bin
  * lib
* Finally `./build.sh` would generate the `vearch/vearch` image

My own images are available at https://hub.docker.com/repository/docker/jinzishuai/vearch

# Usage

* [[Using containers vearch:3.2.6 and plugin:latest manually]]
* [[vearch-plugin API example]]