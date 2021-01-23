ref doc: https://blog.csdn.net/u012052268/article/details/103264626

1. create database

```
(yolo5-zerobox) seki@xubuntu-20:~$ curl -XPUT -H "content-type:application/json" -d '{"name": "testDb"}' http://127.0.0.1:4101/db/_create
{"code":200,"msg":"success","data":{"id":1,"name":"testDb"}}(yolo5-zerobox) seki@xubuntu-20:~$ 
(yolo5-zerobox) seki@xubuntu-20:~$ curl http://127.0.0.1:4101/list/db
{"code":200,"msg":"success","data":[{"id":1,"name":"testDb"}]}(yolo5-zerobox) seki@xubuntu-20:~$ 
```