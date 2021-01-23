# 1. Start Services

## 1. Run vearch-3.2.5 container

* get docker image from [docker hub](https://hub.docker.com/r/vearch/vearch)
```
docker pull vearch/vearch:3.2.5
```
* Run the container
```
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/config$ pwd
/home/seki/src/vearch/config
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/config$ ls
config.go  config.toml  config.toml.example  images
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/config$ docker run --rm -p 8817:8817 -p 9001:9001 -v $PWD/config.toml:/vearch/config.toml  vearch/vearch:3.2.5 all 
```

## 1.2 Start Python Plugin on the host server/VM

Make sure the submodule is checked out
```
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/plugin$ ./bin/run.sh image
```
