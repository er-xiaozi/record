## RDMA学习

### 环境安装

ubuntu 22.04

参考[博客/帖子/2019-06-26-siw.md 在 master ·animeshtrivedi/博客](https://github.com/animeshtrivedi/blog/blob/master/post/2019-06-26-siw.md)

基本环境

```
sudo apt-get install build-essential libelf-dev cmake
sudo apt-get install libibverbs1 libibverbs-dev librdmacm1  librdmacm-dev rdmacm-utils ibverbs-utils
```

插入这两个模块，它们将拉入其余的依赖项（如果需要）。

```
sudo modprobe ib_core
sudo modprobe rdma_ucm
```

**soft-iWARP**

```
sudo modprobe siw
```

添加新设备

```
sudo rdma link add siw0 type siw netdev ens192 
sudo rdma link add siw0_lo type siw netdev lo 
ibv_devices
```

```
lwj@lwj-virtual-machine:~$ ibv_devices
    device                 node GUID
    ------              ----------------
    siw0                020c29fffee457b9
    siw0_lo             020000fffe000000
```

此时，您已经将软件 RDMA 设备连接到 ens192  和 lo netdev。

查看哪个 RDMA 设备连接到哪个物理设备：

```
rdma -d link 
```

移除设备

```
rdma link del siw0_lo
```
按照官方示例 运行rping -s -a 127.0.0.1运行不了，可能是不能使用回环地址，使用ens192 的地址可以

```
#服务器
rping -s -a 192.168.141.146
#客户
rping -c -a 192.168.141.146 -v 
```

下载测试代码：
```
https://github.com/SYaoJun/rdma-example
```

```
lwj@lwj-virtual-machine:~/Desktop/mprpc-main/bin$ ./provider -i test.conf
rpcserverip:192.168.141.146
rpcserverport:8000
zookeeperip:127.0.0.1
zookeeperport:2181
[RDMA Context]: Initialized successfully.
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@log_env@1250: Client environment:zookeeper.version=zookeeper C client 3.8.4
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@log_env@1254: Client environment:host.name=lwj-virtual-machine
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@log_env@1261: Client environment:os.name=Linux
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@log_env@1262: Client environment:os.arch=6.8.0-65-generic
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@log_env@1263: Client environment:os.version=#68~22.04.1-Ubuntu SMP PREEMPT_DYNAMIC Tue Jul 15 18:06:34 UTC 2
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@log_env@1271: Client environment:user.name=lwj
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@log_env@1279: Client environment:user.home=/home/lwj
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@log_env@1291: Client environment:user.dir=/home/lwj/Desktop/mprpc-main/bin
2025-08-29 22:35:19,761:21796(0x7d7906c3df80):ZOO_INFO@zookeeper_init_internal@1335: Initiating client connection, host=127.0.0.1:2181 sessionTimeout=30000 watcher=0x5e61d557dfd0 sessionId=0 sessionPasswd=<null> context=(nil) flags=0
2025-08-29 22:35:19,762:21796(0x7d790575e640):ZOO_INFO@check_events@2987: initiated connection to server 127.0.0.1:2181
2025-08-29 22:35:19,767:21796(0x7d790575e640):ZOO_INFO@finalize_session_establishment@2861: session establishment complete on server 127.0.0.1:2181, sessionId=0x1000003db680024, negotiated timeout=30000 
zookeeper_init success!
RpcProvider start service at ip:192.168.141.146 port:8000
RdmaConnection constructed successfully.
Accepted and established a new RDMA connection.
PostReceive调用
[SERVER] HandleConnection thread started for conn 0x5e62131bb210.
Server received a message of size 43
OnRecv调用
 do GetFriendsList service! userid: 1000
PostSend调用
PostReceive调用
```

```
lwj@lwj-virtual-machine:~/Desktop/mprpc-main/bin$ ./contumer -i test.conf
rpcserverip:192.168.141.146
rpcserverport:8000
zookeeperip:127.0.0.1
zookeeperport:2181
[rpcchannel]: header_size: 36
[rpcchannel]: rpc_header_str: 
FriendServiceRpcGetFriendsList
[rpcchannel]: service_name: FriendServiceRpc
[rpcchannel]: method_name: GetFriendsList
[rpcchannel]: args_str:�
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@log_env@1250: Client environment:zookeeper.version=zookeeper C client 3.8.4
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@log_env@1254: Client environment:host.name=lwj-virtual-machine
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@log_env@1261: Client environment:os.name=Linux
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@log_env@1262: Client environment:os.arch=6.8.0-65-generic
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@log_env@1263: Client environment:os.version=#68~22.04.1-Ubuntu SMP PREEMPT_DYNAMIC Tue Jul 15 18:06:34 UTC 2
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@log_env@1271: Client environment:user.name=lwj
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@log_env@1279: Client environment:user.home=/home/lwj
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@log_env@1291: Client environment:user.dir=/home/lwj/Desktop/mprpc-main/bin
2025-08-29 22:35:21,597:21825(0x77941645bf80):ZOO_INFO@zookeeper_init_internal@1335: Initiating client connection, host=127.0.0.1:2181 sessionTimeout=30000 watcher=0x5d141e13443a sessionId=0 sessionPasswd=<null> context=(nil) flags=0
2025-08-29 22:35:21,598:21825(0x7794157ff640):ZOO_INFO@check_events@2987: initiated connection to server 127.0.0.1:2181
2025-08-29 22:35:21,604:21825(0x7794157ff640):ZOO_INFO@finalize_session_establishment@2861: session establishment complete on server 127.0.0.1:2181, sessionId=0x1000003db680025, negotiated timeout=30000 
zookeeper_init success!
[RDMA Event]: RDMA_CM_EVENT_ADDR_RESOLVED
[RDMA Event]: RDMA_CM_EVENT_ROUTE_RESOLVED
RdmaConnection constructed successfully.
[RDMA Event]: RDMA_CM_EVENT_ESTABLISHED
PostReceive调用
PostSend调用
2025-08-29 22:35:21,610:21825(0x77941645bf80):ZOO_INFO@zookeeper_close@3849: Closing zookeeper sessionId=0x1000003db680025 to 127.0.0.1:2181

2025-08-29 22:35:21,612:21825(0x77941645bf80):ZOO_INFO@zookeeper_close@3872: Freeing zookeeper resources for sessionId=0x1000003db680025

[calluserservice]: rpc GetFriendsList response success!
index: 1name: gao yang
index: 2name: liu hong
index: 3name: wang shuo
RPC call finished. Press Enter to exit.
```

