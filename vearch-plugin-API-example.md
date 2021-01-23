ref doc: 
* https://blog.csdn.net/u012052268/article/details/103264626
  * note that this one is out dated (see https://github.com/vearch/vearch/issues/124#issuecomment-597460897)
* https://github.com/vearch/vearch/blob/master/docs/Quickstart.md

### 1. Create Database

```
(yolo5-zerobox) seki@xubuntu-20:~$ curl -XPUT -H "content-type:application/json" -d '{"name": "testDb"}' http://127.0.0.1:4101/db/_create
{"code":200,"msg":"success","data":{"id":1,"name":"testDb"}}(yolo5-zerobox) seki@xubuntu-20:~$ 
(yolo5-zerobox) seki@xubuntu-20:~$ curl http://127.0.0.1:4101/list/db
{"code":200,"msg":"success","data":[{"id":1,"name":"testDb"}]}(yolo5-zerobox) seki@xubuntu-20:~$ 
```

### 2. Create Space

```json
curl -XPUT -H "content-type: application/json" -d'
{
    "name": "testSpace",
    "dynamic_schema": "strict",
    "partition_num": 2,
    "replica_num": 1,
    "engine": {
        "name": "gamma",
        "index_size": 10000,
        "retrieval_type": "IVFPQ",
        "retrieval_param": {
            "metric_type": "InnerProduct",
            "ncentroids": -1,
            "nsubvector": -1
        }
    },
    "properties": {
        "url": {
            "type": "keyword",
            "index": true
        },
        "feature1": {
            "type": "vector",
            "dimension": 512,
            "format": "normalization"
        }
    }
}
' http://127.0.0.1:4101/space/testDb/_create
```

#### Check the DB and Space

* check db: `curl -X GET http://127.0.0.1:4101/db/testDb -s |jq `
* check space: `curl -X GET http://127.0.0.1:4101/space/testDb/testSpace -s |jq `

### 3. Insert Data

Run this under the plugin repo's bin folder

```
(yolo5-zerobox) seki@xubuntu-20:~/src/python-algorithm-plugin/bin$ pwd
/home/seki/src/python-algorithm-plugin/bin
(yolo5-zerobox) seki@xubuntu-20:~/src/python-algorithm-plugin/bin$ curl -XPOST -H "content-type: application/json"  -d' { "url": "../images/COCO_val2014_000000123599.jpg", "feature1":{"feature":"../images/COCO_val2014_000000123599.jpg"}} ' http://127.0.0.1:4101/testDb/testSpace/AW63W9I4JG6WicwQX_RC
{"_index":"testDb","_type":"testSpace","_id":"AW63W9I4JG6WicwQX_RC","status":200}(yolo5-zerobox) seki@xubuntu-20:~/src/python-algorithm-plugin/bin$ 
```

We can then get it with `curl -XGET http://127.0.0.1:4101/testDb/testSpace/AW63W9I4JG6WicwQX_RC -s |jq`

### 4. Search Image

```
(yolo5-zerobox) seki@xubuntu-20:~/src/python-algorithm-plugin/bin$  curl -H "content-type: application/json" -XPOST -d '{ "query": { "sum": [{"feature":"../images/COCO_val2014_000000123599.jpg", "field":"feature1"}]}}' http://127.0.0.1:4101/testDb/testSpace/_search
{"took":1,"timed_out":false,"_shards":{"total":2,"failed":2},"hits":{"total":0,"max_score":-1}}
```