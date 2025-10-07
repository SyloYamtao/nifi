# NiFi 3节点集群本地部署流程（使用mTLS保护）

## 概述
本文档提供在单机上部署3节点NiFi集群的完整流程，使用mTLS保护集群通讯，无需安装dnsmasq。

## 前置要求
- Java 21
- OpenSSL 3.0+
- 已构建的NiFi发行版

## 1. 环境准备

### 1.1 配置主机名解析
```bash
# 修改 /etc/hosts 文件，添加节点主机名
sudo tee -a /etc/hosts << EOF
127.0.0.1 node1.nifi
127.0.0.1 node2.nifi
127.0.0.1 node3.nifi
EOF

# 验证解析
ping -c 1 node1.nifi
ping -c 1 node2.nifi
ping -c 1 node3.nifi
```

### 1.2 创建工作目录
```bash
mkdir -p ~/nifi-cluster
cd ~/nifi-cluster

# 创建证书目录
mkdir certs
cd certs
```

## 2. 生成TLS证书

### 2.1 生成CA私钥和证书
```bash
# 生成CA私钥
openssl genrsa -aes256 -out ca.key 3072
# 输入CA私钥密码，记住此密码

# 生成CA证书（无过期时间限制）
openssl req -new -x509 -key ca.key -sha256 -out ca.crt \
  -subj "/CN=nifi-ca/OU=nifi/O=NiFi Cluster/C=CN"
```

### 2.2 生成各节点私钥
```bash
# 生成各节点私钥
openssl genrsa -out node1.key 3072
openssl genrsa -out node2.key 3072
openssl genrsa -out node3.key 3072
```

### 2.3 生成证书签名请求(CSR)
```bash
# Node1 CSR
openssl req -new -key node1.key -out node1.csr \
  -subj "/CN=node1.nifi/OU=nifi/O=NiFi Cluster/C=CN" \
  -addext "subjectAltName = DNS:node1.nifi,DNS:localhost,IP:127.0.0.1"

# Node2 CSR
openssl req -new -key node2.key -out node2.csr \
  -subj "/CN=node2.nifi/OU=nifi/O=NiFi Cluster/C=CN" \
  -addext "subjectAltName = DNS:node2.nifi,DNS:localhost,IP:127.0.0.1"

# Node3 CSR
openssl req -new -key node3.key -out node3.csr \
  -subj "/CN=node3.nifi/OU=nifi/O=NiFi Cluster/C=CN" \
  -addext "subjectAltName = DNS:node3.nifi,DNS:localhost,IP:127.0.0.1"
```

### 2.4 使用CA签发节点证书
```bash
# 签发Node1证书（无过期时间限制）
openssl x509 -req -in node1.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out node1.crt -sha256 -copy_extensions=copyall

# 签发Node2证书（无过期时间限制）
openssl x509 -req -in node2.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out node2.crt -sha256 -copy_extensions=copyall

# 签发Node3证书（无过期时间限制）
openssl x509 -req -in node3.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out node3.crt -sha256 -copy_extensions=copyall
```

### 2.5 创建证书链
```bash
# 创建包含完整证书链的文件
cat node1.crt ca.crt > node1.chain.crt
cat node2.crt ca.crt > node2.chain.crt
cat node3.crt ca.crt > node3.chain.crt
```

### 2.6 生成PKCS12格式的密钥库
```bash
# 为每个节点生成keystore (输入导出密码，建议使用: nifi123)
openssl pkcs12 -export -out node1.p12 -inkey node1.key -in node1.chain.crt -name node1
openssl pkcs12 -export -out node2.p12 -inkey node2.key -in node2.chain.crt -name node2
openssl pkcs12 -export -out node3.p12 -inkey node3.key -in node3.chain.crt -name node3

# 生成共享的truststore (输入导出密码，建议使用: nifi123)
keytool -import -trustcacerts -alias ca -file ca.crt -keystore truststore.p12 \
  -storetype PKCS12 -storepass nifi123 -noprompt
```

## 3. 准备NiFi实例

### 3.1 复制NiFi安装文件
```bash
cd ~/nifi-cluster

# 复制3个NiFi实例
cp -r $NIFI_BUILD_PATH node1
cp -r $NIFI_BUILD_PATH node2
cp -r $NIFI_BUILD_PATH node3
```

### 3.2 分发证书到各节点
```bash
# 复制keystore和truststore到各节点
cp certs/node1.p12 node1/conf/keystore.p12
cp certs/truststore.p12 node1/conf/truststore.p12

cp certs/node2.p12 node2/conf/keystore.p12
cp certs/truststore.p12 node2/conf/truststore.p12

cp certs/node3.p12 node3/conf/keystore.p12
cp certs/truststore.p12 node3/conf/truststore.p12
```

### 3.3 创建各节点的数据目录
```bash
# 为每个节点创建独立的数据目录
for node in node1 node2 node3; do
  mkdir -p $node/data/{flowfile_repository,content_repository,provenance_repository,database_repository}
done
```

## 4. 配置NiFi节点

### 4.1 Node1 配置
```bash
cat > node1/conf/nifi.properties << 'EOF'
# Specifies whether or not this instance of NiFi should run an embedded ZooKeeper server
nifi.state.management.embedded.zookeeper.start=true
# Properties file that provides the ZooKeeper properties to use if <nifi.state.management.embedded.zookeeper.start> is set to true
nifi.state.management.embedded.zookeeper.properties=./conf/zookeeper.properties

# Database Settings
nifi.database.directory=./database_repository

# Content Repository
nifi.content.repository.directory.default=./content_repository

# Persistent Provenance Repository Properties
nifi.provenance.repository.directory.default=./provenance_repository

# QuestDB Status History Repository Properties
nifi.status.repository.questdb.persist.location=./status_repository

# NAR Persistence Properties
nifi.nar.persistence.provider.implementation=org.apache.nifi.nar.StandardNarPersistenceProvider
nifi.nar.persistence.provider.properties.directory=./nar_repository

# Site to Site properties
nifi.remote.input.host=node1.nifi
nifi.remote.input.secure=true
nifi.remote.input.socket.port=10443
nifi.remote.input.http.enabled=true

# web properties #
nifi.web.https.host=node1.nifi
nifi.web.https.port=18443
nifi.web.https.network.interface.default=

# security properties #
nifi.sensitive.props.key=MySecureNiFiKey2024!
nifi.sensitive.props.algorithm=NIFI_PBKDF2_AES_GCM_256

nifi.security.autoreload.enabled=false
nifi.security.autoreload.interval=10 secs
nifi.security.keystore=./conf/keystore.p12
nifi.security.keystore.certificate=
nifi.security.keystore.privateKey=
nifi.security.keystoreType=PKCS12
nifi.security.keystorePasswd=nifi123
nifi.security.keyPasswd=nifi123
nifi.security.truststore=./conf/truststore.p12
nifi.security.truststore.certificate=
nifi.security.truststoreType=PKCS12
nifi.security.truststorePasswd=nifi123

# cluster common properties (all nodes must have same values) #
nifi.cluster.protocol.is.secure=true

# cluster node properties (only configure for cluster nodes) #
nifi.cluster.is.node=true
nifi.cluster.leader.election.implementation=CuratorLeaderElectionManager
nifi.cluster.node.address=node1.nifi
nifi.cluster.node.protocol.port=11443

# cluster load balancing properties #
nifi.cluster.load.balance.host=node1.nifi
nifi.cluster.load.balance.port=16342

# zookeeper properties, used for cluster management #
nifi.zookeeper.connect.string=node1.nifi:12181,node2.nifi:12182,node3.nifi:12183
nifi.zookeeper.connect.timeout=10 secs
nifi.zookeeper.session.timeout=10 secs
nifi.zookeeper.root.node=/nifi
nifi.zookeeper.client.secure=true
nifi.zookeeper.security.keystore=./conf/keystore.p12
nifi.zookeeper.security.keystoreType=PKCS12
nifi.zookeeper.security.keystorePasswd=nifi123
nifi.zookeeper.security.truststore=./conf/truststore.p12
nifi.zookeeper.security.truststoreType=PKCS12
nifi.zookeeper.security.truststorePasswd=nifi123
nifi.zookeeper.jute.maxbuffer=

EOF
```

### 4.2 Node2 配置
```bash
# 复制Node1配置并修改关键参数
cp node1/conf/nifi.properties node2/conf/nifi.properties

# 修改Node2特定配置
sed -i '' 's/node1.nifi/node2.nifi/g' node2/conf/nifi.properties
sed -i '' 's/nifi.web.https.port=18443/nifi.web.https.port=18444/g' node2/conf/nifi.properties
sed -i '' 's/nifi.web.https.host=node1.nifi/nifi.web.https.host=node2.nifi/g' node2/conf/nifi.properties
sed -i '' 's/nifi.cluster.node.protocol.port=11443/nifi.cluster.node.protocol.port=11444/g' node2/conf/nifi.properties
sed -i '' 's/nifi.cluster.node.address=node1.nifi/nifi.cluster.node.address=node2.nifi/g' node2/conf/nifi.properties
sed -i '' 's/nifi.remote.input.socket.port=10443/nifi.remote.input.socket.port=10444/g' node2/conf/nifi.properties
sed -i '' 's/nifi.remote.input.host=node1.nifi/nifi.remote.input.host=node2.nifi/g' node2/conf/nifi.properties
```

### 4.3 Node3 配置
```bash
# 复制Node1配置并修改关键参数
cp node1/conf/nifi.properties node3/conf/nifi.properties

# 修改Node3特定配置
sed -i '' 's/node1.nifi/node3.nifi/g' node3/conf/nifi.properties
sed -i '' 's/nifi.web.https.port=8443/nifi.web.https.port=8445/g' node3/conf/nifi.properties
sed -i '' 's/nifi.web.https.host=node1.nifi/nifi.web.https.host=node3.nifi/g' node2/conf/nifi.properties
sed -i '' 's/nifi.cluster.node.protocol.port=11443/nifi.cluster.node.protocol.port=11445/g' node3/conf/nifi.properties
sed -i '' 's/nifi.cluster.node.address=node1.nifi/nifi.cluster.node.address=node3.nifi/g' node2/conf/nifi.properties
sed -i '' 's/nifi.remote.input.socket.port=10443/nifi.remote.input.socket.port=10445/g' node3/conf/nifi.properties
sed -i '' 's/nifi.remote.input.host=node1.nifi/nifi.remote.input.host=node3.nifi/g' node2/conf/nifi.properties
```

### 4.4 配置ZooKeeper
#### Node1
```bash
# 为每个节点创建ZooKeeper配置
for node in node1; do
cat > $node/conf/zookeeper.properties << 'EOF'
secureClientPort=12181
serverCnxnFactory=org.apache.zookeeper.server.NettyServerCnxnFactory

ssl.keyStore.location=keystore.p12
ssl.keyStore.password=nifi123
ssl.trustStore.location=truststore.p12
ssl.trustStore.password=nifi123
ssl.hostnameVerification=false

server.1=node1.nifi:12888:13888;12181
server.2=node2.nifi:14888:15888;12182
server.3=node3.nifi:16888:17888;12183
EOF
done
```
#### Node2
```bash
# 为每个节点创建ZooKeeper配置
for node in node2; do
cat > $node/conf/zookeeper.properties << 'EOF'
secureClientPort=12182
serverCnxnFactory=org.apache.zookeeper.server.NettyServerCnxnFactory

ssl.keyStore.location=keystore.p12
ssl.keyStore.password=nifi123
ssl.trustStore.location=truststore.p12
ssl.trustStore.password=nifi123
ssl.hostnameVerification=false

server.1=node1.nifi:12888:13888;12181
server.2=node2.nifi:14888:15888;12182
server.3=node3.nifi:16888:17888;12183
EOF
done
```
#### Node3
```bash
# 为每个节点创建ZooKeeper配置
for node in node3; do
cat > $node/conf/zookeeper.properties << 'EOF'
secureClientPort=12183
serverCnxnFactory=org.apache.zookeeper.server.NettyServerCnxnFactory

ssl.keyStore.location=keystore.p12
ssl.keyStore.password=nifi123
ssl.trustStore.location=truststore.p12
ssl.trustStore.password=nifi123
ssl.hostnameVerification=false

server.1=node1.nifi:12888:13888;12181
server.2=node2.nifi:14888:15888;12182
server.3=node3.nifi:16888:17888;12183
EOF
done
```
### 4.5 配置状态管理
```bash
# 为每个节点创建状态管理配置
for node in node1 node2 node3; do
cat > $node/conf/state-management.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<stateManagement>
    <local-provider>
        <id>local-provider</id>
        <class>org.apache.nifi.controller.state.providers.local.WriteAheadLocalStateProvider</class>
        <property name="Directory">./data/local-state</property>
        <property name="Always Sync">false</property>
        <property name="Partitions">16</property>
        <property name="Checkpoint Interval">2 mins</property>
    </local-provider>
    <cluster-provider>
        <id>zk-provider</id>
        <class>org.apache.nifi.controller.state.providers.zookeeper.ZooKeeperStateProvider</class>
        <property name="Connect String">node1.nifi:12181,node2.nifi:12182,node3.nifi:12183</property>
        <property name="Root Node">/nifi</property>
        <property name="Session Timeout">10 seconds</property>
        <property name="Access Control">Open</property>
    </cluster-provider>
</stateManagement>
EOF
done
```

### 4.6 配置用户认证
```bash
# 为每个节点创建初始用户配置
for node in node1 node2 node3; do
cat > $node/conf/login-identity-providers.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<loginIdentityProviders>
    <provider>
        <identifier>single-user-provider</identifier>
        <class>org.apache.nifi.authentication.single.user.SingleUserLoginIdentityProvider</class>
        <property name="Username">admin</property>
        <property name="Password">$2b$12$7lK9gw9c6bcIZC42a305/expAhj2jh/2eDAj/kFp5W7o3YjF0o9UW</property>
    </provider>
</loginIdentityProviders>
EOF
done
```

## 5. 启动集群

### 5.1 设置权限
```bash
# 确保脚本可执行
chmod +x node1/bin/nifi.sh
chmod +x node2/bin/nifi.sh
chmod +x node3/bin/nifi.sh
```

### 5.2 启动节点
```bash
# 启动Node1
cd node1
./bin/nifi.sh start
cd ..

# 等待5秒
sleep 5

# 启动Node2
cd node2
./bin/nifi.sh start
cd ..

# 等待5秒
sleep 5

# 启动Node3
cd node3
./bin/nifi.sh start
cd ..
```

### 5.3 监控启动状态
```bash
# 查看各节点启动日志
echo "=== Node1 Logs ==="
tail -f node1/logs/nifi-app.log &

echo "=== Node2 Logs ==="
tail -f node2/logs/nifi-app.log &

echo "=== Node3 Logs ==="
tail -f node3/logs/nifi-app.log &

# 等待看到 "NiFi has started" 消息
```

### 5.4 检查集群状态
```bash
# 检查进程状态
./node1/bin/nifi.sh status
./node2/bin/nifi.sh status
./node3/bin/nifi.sh status

# 检查端口监听
netstat -an | grep -E "(18443|18444|18445|11443|11444|11445|10443|10444|10445|2181)"
```

## 6. 访问集群

### 6.1 获取初始密码
```bash
# 查看生成的用户名和密码（首次启动时）
grep -A 2 -B 2 "Generated Username" node1/logs/nifi-app.log
```

### 6.2 访问Web界面
- Node1: https://node1.nifi:18443/nifi
- Node2: https://node2.nifi:18444/nifi  
- Node3: https://node3.nifi:18445/nifi

**用户名**: admin  
**密码**: admin (在login-identity-providers.xml中配置的默认密码)

### 6.3 信任证书
由于使用自签名证书，浏览器会显示安全警告。可以：
1. 点击"高级" -> "继续访问"
2. 或将CA证书导入浏览器受信任的根证书颁发机构

## 7. 验证集群

### 7.1 检查集群状态
在NiFi Web界面中：
1. 在右上角菜单选择 "Cluster"
2. 应该看到3个节点，状态都是 "CONNECTED"

### 7.2 测试集群功能
1. 在任一节点创建一个简单的数据流
2. 在其他节点应该能看到相同的数据流
3. 可以在不同节点上执行相同的操作

## 8. 停止集群

```bash
# 停止所有节点
./node1/bin/nifi.sh stop
./node2/bin/nifi.sh stop
./node3/bin/nifi.sh stop

# 等待进程完全停止
sleep 10

# 验证进程已停止
ps aux | grep nifi
```

## 9. 常见问题排查

### 9.1 启动失败
```bash
# 检查端口冲突
netstat -an | grep -E "(18443|18444|18445)"

# 检查Java版本
java -version

# 检查文件权限
ls -la node*/bin/nifi.sh
```

### 9.2 集群连接问题
```bash
# 检查ZooKeeper连接
echo "stat" | nc localhost 12181

# 检查集群端口
netstat -an | grep -E "(11443|11444|11445)"

# 查看集群相关日志
grep -i cluster node*/logs/nifi-app.log
```

### 9.3 证书问题
```bash
# 验证证书
openssl x509 -in certs/node1.crt -text -noout

# 检查keystore
keytool -list -v -keystore node1/conf/keystore.p12 -storetype PKCS12
```

## 10. 生产环境注意事项

1. **修改默认密码**: 更改login-identity-providers.xml中的默认密码
2. **证书管理**: 使用企业CA签发的证书
3. **外部ZooKeeper**: 使用专用的ZooKeeper集群
4. **负载均衡**: 配置反向代理进行负载均衡
5. **监控**: 配置适当的监控和告警
6. **备份**: 定期备份配置和数据

---

这个部署方案提供了完整的本地3节点NiFi集群，使用mTLS保护所有节点间通讯，无需额外的DNS服务。
