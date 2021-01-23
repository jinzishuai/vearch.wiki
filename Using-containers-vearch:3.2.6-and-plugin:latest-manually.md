# Images

```
(yolo5-zerobox) seki@xubuntu-20:~$ docker images
REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
jinzishuai/vearch          3.2.6               32be736171e0        5 days ago          1.35GB
vearch/vearch_env          3.2.5               a6c7c97ece91        11 days ago         2.65GB
vearch/plugin              latest              437c88fdb7e5        13 days ago         3.44GB
```

# Start the vearch container

Use a copy of the [config.toml.example from the repo](https://github.com/vearch/vearch/blob/master/config/config.toml.example)

```bash
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/config$ pwd
/home/seki/src/vearch/config
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/config$ ls
config.go  config.toml  config.toml.example
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/config$ docker run --rm -p 8817:8817 -p 9001:9001 -v $PWD/config.toml:/vearch/config.toml  jinzishuai/vearch:3.2.6 all 
2021/01/23 18:23:05 startup.go:65: [ERROR] start server by version:[3.2.5] commitID:[80bed7cd53da326da7476351787704cff46f4890]
2021/01/23 18:23:05 startup.go:74: [ERROR] The Config File Is: /vearch/config.toml
2021-01-23 18:23:05.176482 I | embed: name = m1
2021-01-23 18:23:05.176597 I | embed: data dir = datas/
2021-01-23 18:23:05.176682 I | embed: member dir = datas/member
2021-01-23 18:23:05.176762 I | embed: heartbeat = 100ms
2021-01-23 18:23:05.176906 I | embed: election = 3000ms
2021-01-23 18:23:05.176999 I | embed: snapshot count = 100000
2021-01-23 18:23:05.177081 I | embed: advertise client URLs = http://127.0.0.1:2370
2021-01-23 18:23:05.177198 W | etcdserver: MaxRequestBytes 33554432 exceeds maximum recommended size 10485760
2021-01-23 18:23:05.196184 I | etcdserver: starting member 54af7afd5f50e611 in cluster 5a5884f27bea9abc
{"level":"info","ts":1611426185.1964877,"caller":"raft/raft.go:712","msg":"54af7afd5f50e611 became follower at term 0"}
{"level":"info","ts":1611426185.196693,"caller":"raft/raft.go:389","msg":"newRaft 54af7afd5f50e611 [peers: [], term: 0, commit: 0, applied: 0, lastindex: 0, lastterm: 0]"}
{"level":"info","ts":1611426185.1968234,"caller":"raft/raft.go:712","msg":"54af7afd5f50e611 became follower at term 1"}
2021-01-23 18:23:05.202485 W | auth: simple token is not cryptographically signed
2021-01-23 18:23:05.205302 I | etcdserver: starting server... [version: 3.3.0+git, cluster version: to_be_decided]
2021-01-23 18:23:05.207674 I | etcdserver: 54af7afd5f50e611 as single-node; fast-forwarding 29 ticks (election ticks 30)
2021-01-23 18:23:05.208053 I | embed: listening for peers on 127.0.0.1:2390
2021-01-23 18:23:05.208260 I | etcdserver/membership: added member 54af7afd5f50e611 [http://127.0.0.1:2390] to cluster 5a5884f27bea9abc
{"level":"info","ts":1611426186.7976134,"caller":"raft/raft.go:922","msg":"54af7afd5f50e611 is starting a new election at term 1"}
{"level":"info","ts":1611426186.7976484,"caller":"raft/raft.go:741","msg":"54af7afd5f50e611 became pre-candidate at term 1"}
{"level":"info","ts":1611426186.7976618,"caller":"raft/raft.go:820","msg":"54af7afd5f50e611 received MsgPreVoteResp from 54af7afd5f50e611 at term 1"}
{"level":"info","ts":1611426186.7976766,"caller":"raft/raft.go:725","msg":"54af7afd5f50e611 became candidate at term 2"}
{"level":"info","ts":1611426186.7976873,"caller":"raft/raft.go:820","msg":"54af7afd5f50e611 received MsgVoteResp from 54af7afd5f50e611 at term 2"}
{"level":"info","ts":1611426186.7976975,"caller":"raft/raft.go:777","msg":"54af7afd5f50e611 became leader at term 2"}
{"level":"info","ts":1611426186.7977111,"caller":"raft/node.go:330","msg":"raft.node: 54af7afd5f50e611 elected leader 54af7afd5f50e611 at term 2"}
2021-01-23 18:23:06.798584 I | etcdserver: setting up the initial cluster version to 3.3
2021-01-23 18:23:06.798638 I | etcdserver: published {Name:m1 ClientURLs:[http://127.0.0.1:2370]} to cluster 5a5884f27bea9abc
[GIN-debug] [WARNING] Creating an Engine instance with the Logger and Recovery middleware already attached.

[GIN-debug] [WARNING] Running in "debug" mode. Switch to "release" mode in production.
 - using env:	export GIN_MODE=release
 - using code:	gin.SetMode(gin.ReleaseMode)

[GIN-debug] GET    /                         --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /clean_lock               --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /list/server              --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /list/db                  --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /list/space               --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /list/partition           --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /list/router              --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /register                 --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /register_partition       --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /register_router          --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] PUT    /db/_create               --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] DELETE /db/:db                   --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /db/:db                   --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /db/modify                --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] PUT    /space/:db_name/_create   --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /space/:db_name/:space_name --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] DELETE /space/:db_name/:space_name --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /space/:db_name/:space_name --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /partition/change_member  --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /schedule/recover_server  --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /schedule/change_replicas --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /schedule/fail_server/list --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] DELETE /schedule/fail_server/:node_id --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] POST   /meta/remove_server       --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /_cluster/health          --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] GET    /_cluster/stats           --> github.com/vearch/vearch/util/server/vearchhttp.(*BaseHandler).TimeOutEndHandler-fm (7 handlers)
[GIN-debug] Listening and serving HTTP on :8817
2021-01-23 18:23:06.799236 I | embed: ready to serve client requests
2021-01-23 18:23:06.799837 N | embed: serving insecure client requests on 127.0.0.1:2370, this is strongly discouraged!
***************** monitoring start in Port: 8818
2021-01-23 18:23:06.802633 N | etcdserver/membership: set the initial cluster version to 3.3
2021-01-23 18:23:06.802806 I | etcdserver/api: enabled capabilities for version 3.3
[GIN] 2021/01/23 - 18:23:06 | 200 |    1.721719ms |       127.0.0.1 | POST     /register?clusterName=cbdb&nodeID=1
2021/01/23 18:23:06 server.go:174: INFO : server pid:1
[GIN] 2021/01/23 - 18:23:06 | 200 |      18.373µs |       127.0.0.1 | POST     /register_router?clusterName=cbdb
```

# Run the plugin container interactively

## Find out the vearch container IP

```
(yolo5-zerobox) seki@xubuntu-20:~/src/Glow-PyTorch$ docker inspect 73b4526ecb52|grep IPAddress
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.2",
                    "IPAddress": "172.17.0.2",
```

## Start Plugin container  in bash

```
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/config$ docker run --rm -p 4101:4101 -it --entrypoint /bin/bash vearch/plugin:latest
(app-root) bash-4.2# 
```



### Modify `config.py`

Replace `127.0.0.1` with the vearch container IP found earlier:
```python
master_address = 'http://172.17.0.2:8817'
router_address = 'http://172.17.0.2:9001'
```

### Start the `main.py` service

```bash
(app-root) bash-4.2#  python main.py --model_name=image_retrieval
Looking in indexes: https://pypi.tuna.tsinghua.edu.cn/simple
Requirement already satisfied: torchvision in /opt/app-root/lib/python3.6/site-packages (0.8.2)
Requirement already satisfied: torch in /opt/app-root/lib/python3.6/site-packages (1.7.1)
Requirement already satisfied: numpy in /opt/app-root/lib/python3.6/site-packages (from torch) (1.19.5)
Requirement already satisfied: typing-extensions in /opt/app-root/lib/python3.6/site-packages (from torch) (3.7.4.3)
Requirement already satisfied: dataclasses in /opt/app-root/lib/python3.6/site-packages (from torch) (0.8)
Requirement already satisfied: pillow>=4.1.1 in /opt/app-root/lib/python3.6/site-packages (from torchvision) (8.1.0)
/opt/app-root/lib/python3.6/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
  return torch._C._cuda_getDeviceCount() > 0
Downloading: "https://download.pytorch.org/models/vgg16-397923af.pth" to /opt/app-root/src/.cache/torch/hub/checkpoints/vgg16-397923af.pth
100.0%
load model success

```

# We can run the plugin directly on the hosting server/VM

```
(yolo5-zerobox) seki@xubuntu-20:~/src/vearch/plugin$ ./bin/run.sh image
```
It will install the dependent python libraries and download the weights. No need to update IPs.


# Testing

* Issue curl command
```
(yolo5-zerobox) seki@xubuntu-20:~/src/Glow-PyTorch$ curl http://127.0.0.1:4101/list/db
{"code":200,"msg":"success","data":[]} 
```
* Check plugin container output:
```
[I 210123 19:13:59 web:2243] 200 GET /list/db (172.17.0.1) 14.73ms
```
* Check vearch container output
```
[GIN] 2021/01/23 - 19:13:59 | 200 |     323.307µs |      172.17.0.3 | GET      /list/db
```

This means the traffic is forwarded successfully from the plugin to the vearch core container.
