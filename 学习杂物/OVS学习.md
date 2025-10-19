## OVS学习

### 1.安装

下载ovs源码

```
wget http://openvswitch.org/releases/openvswitch-3.2.6.tar.gz
```

编译安装

```
tar -zxvf openvswitch-3.2.6.tar.gz
cd openvswitch-3.2.6 
sudo ./boot.sh
sudo ./configure
sudo make && sudo make install

```

启动ovsdb-server

```
sudo ovsdb-server --remote=punix:/usr/local/var/run/openvswitch/db.sock \
             --remote=db:Open_vSwitch,Open_vSwitch,manager_options \
             --private-key=db:Open_vSwitch,SSL,private_key \
             --certificate=db:Open_vSwitch,SSL,certificate \
             --bootstrap-ca-cert=db:Open_vSwitch,SSL,ca_cert \
             --pidfile --detach
```

```
sudo ovs-vsctl --no-wait init
```

```
sudo ovs-vswitchd --pidfile --detach
```

隧道技术

gre

