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

# 2. Follow the [QuickStart](https://github.com/vearch/vearch/blob/master/docs/Quickstart.md)

* create db: `curl -XPUT -H "content-type:application/json" -d '{"name": "test"}' http://127.0.0.1:4101/db/_create`
* create space: 
```
curl -XPUT -H "content-type: application/json" -d' { "name": "test",
"dynamic_schema": "strict", "partition_num": 2, "replica_num": 1, "engine":
{"name":"gamma","index_size":10000,	"retrieval_type": "IVFPQ", "retrieval_param": {"metric_type": "InnerProduct","ncentroids": -1,"nsubvector": -1}}, "properties": { "url": { "type": "keyword", "index":true}, "feature1": { "type": "vector", "dimension":512, "format": "normalization"}}} ' http://127.0.0.1:4101/space/test/_create
```
* insert data
```
seki@xubuntu-20:~$ curl -XPOST -H "content-type: application/json"  -d' { "url": "../images/COCO_val2014_000000123599.jpg", "feature1":{"feature":"../images/COCO_val2014_000000123599.jpg"}} ' http://127.0.0.1:4101/test/test/AW63W9I4JG6WicwQX_RC
{"_index":"test","_type":"test","_id":"AW63W9I4JG6WicwQX_RC","status":200}
```
Note that the output is not exactly the same as in the documentation.
* search
```
seki@xubuntu-20:~$ curl -H "content-type: application/json" -XPOST -d '{ "query": { "sum": [{"feature":"../images/COCO_val2014_000000123599.jpg", "field":"feature1"}]}}' http://127.0.0.1:4101/test/test/_search
{"took":0,"timed_out":false,"_shards":{"total":2,"failed":2},"hits":{"total":0,"max_score":-1}}
```