### 单机部署 ClickHouse 集群 + ZooKeeper + Grafana 完整指南（含详细代码）

------

#### **环境准备**

**目标**：安装 Docker、Docker Compose（可选）、基础依赖。

```
# 更新系统包索引
sudo apt update && sudo apt upgrade -y

# 安装基础工具（curl、wget、net-tools 等）
sudo apt install -y curl wget net-tools gnupg2 software-properties-common

# 安装 Docker（官方源）
sudo apt install -y apt-transport-https ca-certificates
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin
sudo systemctl enable --now docker  # 启动并启用 Docker 服务

# 验证 Docker 安装
sudo docker run --rm hello-world
```

------

#### **步骤 1：部署 ZooKeeper 集群（3节点）**

**目标**：通过 Docker 部署 3 节点 ZooKeeper 集群，用于协调 ClickHouse 集群。

##### **1.1 创建 Docker 网络**

```
sudo docker network create clickhouse-zk-net  # 创建专用网络
```

##### **1.2 启动 ZooKeeper 节点**

每个节点需要唯一 ID（1-3）和对应的端口映射（2181 对外暴露，2888/3888 用于集群通信）。

```
# 节点1
sudo docker run -d \
  --name zookeeper-node1 \
  --network clickhouse-zk-net \
  -p 2181:2181 -p 2888:2888 -p 3888:3888 \
  -e ZOO_MY_ID=1 \
  -e ZOO_SERVERS="server.1=zookeeper-node1:2888:3888;2181 server.2=zookeeper-node2:2888:3888;2181 server.3=zookeeper-node3:2888:3888;2181" \
  zookeeper:3.8

# 节点2
sudo docker run -d \
  --name zookeeper-node2 \
  --network clickhouse-zk-net \
  -p 2182:2181 -p 2889:2888 -p 3889:3888 \
  -e ZOO_MY_ID=2 \
  -e ZOO_SERVERS="server.1=zookeeper-node1:2888:3888;2181 server.2=zookeeper-node2:2888:3888;2181 server.3=zookeeper-node3:2888:3888;2181" \
  zookeeper:3.8

# 节点3
sudo docker run -d \
  --name zookeeper-node3 \
  --network clickhouse-zk-net \
  -p 2183:2181 -p 2890:2888 -p 3890:3888 \
  -e ZOO_MY_ID=3 \
  -e ZOO_SERVERS="server.1=zookeeper-node1:2888:3888;2181 server.2=zookeeper-node2:2888:3888;2181 server.3=zookeeper-node3:2888:3888;2181" \
  zookeeper:3.8
```

##### **1.3 验证 ZooKeeper 集群状态**

```sql
# 检查节点是否运行
sudo docker ps | grep zookeeper

# 验证集群健康（每个节点应返回 "imok"）
echo ruok | nc 127.0.0.1 2181  # 节点1
echo ruok | nc 127.0.0.1 2182  # 节点2
echo ruok | nc 127.0.0.1 2183  # 节点3
```

------

#### **步骤 2：部署 ClickHouse 集群（3节点）**

**目标**：通过 Docker 部署 3 节点 ClickHouse 集群，连接到 ZooKeeper 集群，并配置集群拓扑。

##### **2.1 启动 ClickHouse 节点**

每个节点映射 9000（原生 TCP 端口）和 8123（HTTP 端口），并加入同一 Docker 网络。

```xml
# 安装 clickhouse
sudo docker pull --disable-content-trust clickhouse/clickhouse-server:23.11.4

# 节点1（监听 9000 -> 127.0.0.1:9000）
docker run -d --name clickhouse-node1 --network clickhouse-zk-net -p 9000:9000 -p 8123:8123 -v /var/lib/clickhouse-node1:/var/lib/clickhouse clickhouse/clickhouse-server

# 节点2（监听 9001 -> 127.0.0.1:9001）
docker run -d --name clickhouse-node2 --network clickhouse-zk-net -p 9001:9000 -p 8124:8123 -v /var/lib/clickhouse-node2:/var/lib/clickhouse clickhouse/clickhouse-server

# 节点3（监听 9002 -> 127.0.0.1:9002）
docker run -d --name clickhouse-node3 --network clickhouse-zk-net -p 9002:9000 -p 8125:8123 -v /var/lib/clickhouse-node3:/var/lib/clickhouse clickhouse/clickhouse-server
```

##### **2.2 配置 ClickHouse 集群**

创建users.xml文件

```xml
cat > users.xml << 'EOF'
<clickhouse>
    <!-- See also the files in users.d directory where the settings can be overridden. -->

    <!-- Profiles of settings. -->
    <profiles>
        <!-- Default settings. -->
        <default>
            <!-- <async_insert>1</async_insert> -->
        </default>

        <!-- Profile that allows only read queries. -->
        <readonly>
            <readonly>1</readonly>
        </readonly>
    </profiles>

    <!-- Users and ACL. -->
    <users>
        <!-- If user name was not specified, 'default' user is used. -->
        <default>
            <!-- See also the files in users.d directory where the password can be overridden.

                 Password could be specified in plaintext or in SHA256 (in hex format).

                 If you want to specify password in plaintext (not recommended), place it in 'password' element.
                 Example: <password>qwerty</password>.
                 Password could be empty.

                 If you want to specify SHA256, place it in 'password_sha256_hex' element.
                 Example: <password_sha256_hex>65e84be33532fb784c48129675f9eff3a682b27168c0ea744b2cf58ee02337c5</password_sha256_hex>
                 Restrictions of SHA256: impossibility to connect to ClickHouse using MySQL JS client (as of July 2019).

                 If you want to specify double SHA1, place it in 'password_double_sha1_hex' element.
                 Example: <password_double_sha1_hex>e395796d6546b1b65db9d665cd43f0e858dd4303</password_double_sha1_hex>

                 If you want to specify a previously defined LDAP server (see 'ldap_servers' in the main config) for authentication,
                  place its name in 'server' element inside 'ldap' element.
                 Example: <ldap><server>my_ldap_server</server></ldap>

                 If you want to authenticate the user via Kerberos (assuming Kerberos is enabled, see 'kerberos' in the main config),
                  place 'kerberos' element instead of 'password' (and similar) elements.
                 The name part of the canonical principal name of the initiator must match the user name for authentication to succeed.
                 You can also place 'realm' element inside 'kerberos' element to further restrict authentication to only those requests
                  whose initiator's realm matches it.
                 Example: <kerberos />
                 Example: <kerberos><realm>EXAMPLE.COM</realm></kerberos>

                 How to generate decent password:
                 Execute: PASSWORD=$(base64 < /dev/urandom | head -c8); echo "$PASSWORD"; echo -n "$PASSWORD" | sha256sum | tr -d '-'
                 In first line will be password and in second - corresponding SHA256.

                 How to generate double SHA1:
                 Execute: PASSWORD=$(base64 < /dev/urandom | head -c8); echo "$PASSWORD"; echo -n "$PASSWORD" | sha1sum | tr -d '-' | xxd -r -p | sha1sum | tr -d '-'
                 In first line will be password and in second - corresponding double SHA1.
            -->
            <password>wzw123456</password>

            <!-- List of networks with open access.

                 To open access from everywhere, specify:
                    <ip>::/0</ip>

                 To open access only from localhost, specify:
                    <ip>::1</ip>
                    <ip>127.0.0.1</ip>

                 Each element of list has one of the following forms:
                 <ip> IP-address or network mask. Examples: 213.180.204.3 or 10.0.0.1/8 or 10.0.0.1/255.255.255.0
                     2a02:6b8::3 or 2a02:6b8::3/64 or 2a02:6b8::3/ffff:ffff:ffff:ffff::.
                 <host> Hostname. Example: server01.clickhouse.com.
                     To check access, DNS query is performed, and all received addresses compared to peer address.
                 <host_regexp> Regular expression for host names. Example, ^server\d\d-\d\d-\d\.clickhouse\.com$
                     To check access, DNS PTR query is performed for peer address and then regexp is applied.
                     Then, for result of PTR query, another DNS query is performed and all received addresses compared to peer address.
                     Strongly recommended that regexp is ends with $
                 All results of DNS requests are cached till server restart.
            -->
            <networks>
                <ip>::/0</ip>
            </networks>

            <!-- Settings profile for user. -->
            <profile>default</profile>

            <!-- Quota for user. -->
            <quota>default</quota>

            <!-- User can create other users and grant rights to them. -->
            <access_management>1</access_management>

            <!-- User can manipulate named collections. -->
            <named_collection_control>1</named_collection_control>
            <show_named_collections>1</show_named_collections>
            <show_named_collections_secrets>1</show_named_collections_secrets>

            <!-- User permissions can be granted here -->
            <!--
            <grants>
                <query>GRANT ALL ON *.*</query>
            </grants>
            -->
        </default>
    </users>

    <!-- Quotas. -->
    <quotas>
        <!-- Name of quota. -->
        <default>
            <!-- Limits for time interval. You could specify many intervals with different limits. -->
            <interval>
                <!-- Length of interval. -->
                <duration>3600</duration>

                <!-- No limits. Just calculate resource usage for time interval. -->
                <queries>0</queries>
                <errors>0</errors>
                <result_rows>0</result_rows>
                <read_rows>0</read_rows>
                <execution_time>0</execution_time>
            </interval>
        </default>
    </quotas>
</clickhouse>
EOF

# 将配置文件复制到所有 ClickHouse 节点
sudo docker cp users.xml clickhouse-node1:/etc/clickhouse-server/
sudo docker cp users.xml clickhouse-node2:/etc/clickhouse-server/
sudo docker cp users.xml clickhouse-node3:/etc/clickhouse-server/

```

需要为每个节点添加集群配置文件（`config.d/cluster.xml`），定义集群拓扑和 ZooKeeper 连接。

```
# 创建集群配置文件（所有节点共享）
cat > cluster.xml << 'EOF'
<yandex>
    <remote_servers>
        <clickhouse_cluster>
            <shard>
                <replica>
                    <host>clickhouse-node1</host>  <!-- 注意：使用 Docker 内部主机名 -->
                    <port>9000</port>
                </replica>
            </shard>
            <shard>
                <replica>
                    <host>clickhouse-node2</host>
                    <port>9000</port>
                </replica>
            </shard>
            <shard>
                <replica>
                    <host>clickhouse-node3</host>
                    <port>9000</port>
                </replica>
            </shard>
        </clickhouse_cluster>
    </remote_servers>

    <zookeeper>
        <node>
            <host>zookeeper-node1</host>  <!-- ZooKeeper 节点在 Docker 内部的主机名 -->
            <port>2181</port>
        </node>
        <node>
            <host>zookeeper-node2</host>
            <port>2181</port>
        </node>
        <node>
            <host>zookeeper-node3</host>
            <port>2181</port>
        </node>
    </zookeeper>

    <users>
        <!-- 默认用户（用于 Grafana 连接） -->
        <default>
            <password>wzw123456</password>  <!-- Grafana 数据源密码 -->
            <networks incl="hosts" replace="remove"/>
            <profile>default</profile>
            <quota>default</quota>
        </default>
    </users>
</yandex>
EOF

# 将配置文件复制到所有 ClickHouse 节点
sudo docker cp cluster.xml clickhouse-node1:/etc/clickhouse-server/config.d/
sudo docker cp cluster.xml clickhouse-node2:/etc/clickhouse-server/config.d/
sudo docker cp cluster.xml clickhouse-node3:/etc/clickhouse-server/config.d/

# 重启节点使配置生效
sudo docker restart clickhouse-node1 clickhouse-node2 clickhouse-node3
```

##### **2.3 验证集群状态**

```
# 进入任意节点的容器内部
docker exec -it clickhouse-node1 bash

# 连接到任意节点（如 node1）
clickhouse-client --host 127.0.0.1 --port 9000 --user default --password wzw123456

-- 查看集群状态
SELECT * FROM system.clusters WHERE cluster = 'clickhouse_cluster';

-- 预期输出应包含 3 个 shard 和 3 个 replica
```

------

#### **步骤 3：创建多用户并配置 QueryLog**

**目标**：创建 `admin`（管理员）和 `user1`/`user2`/`user3`（测试用户），并启用查询日志上报。

##### **3.1 创建用户和权限**

```
# 连接到 node1（使用默认用户）
clickhouse-client --host 127.0.0.1 --port 9000 --user default --password wzw123456

-- 创建管理员用户（可选，用于管理）
CREATE USER admin IDENTIFIED WITH sha256_password BY 'wzw123456';
GRANT ALL ON *.* TO admin WITH GRANT OPTION;

-- 创建测试用户（user1/user2/user3）
CREATE USER user1 IDENTIFIED WITH sha256_password BY 'wzw123456';
CREATE USER user2 IDENTIFIED WITH sha256_password BY 'wzw123456';
CREATE USER user3 IDENTIFIED WITH sha256_password BY 'wzw123456';

-- 授予用户查询 system.query_log_distributed 的权限（后续上报日志需要）
GRANT SELECT ON system.query_log_distributed TO user1, user2, user3;
```

![image-20250726132303800](C:\Users\zhang\AppData\Roaming\Typora\typora-user-images\image-20250726132303800.png)

##### **3.2 配置分布式查询日志**

ClickHouse 默认记录本地查询日志，需将其转换为分布式表，以便汇总所有节点的日志。

```
-- 在 node1 上执行（集群配置会自动同步到其他节点）
CREATE TABLE system.query_log_distributed ON CLUSTER clickhouse_cluster
ENGINE = Distributed(clickhouse_cluster, system, query_log);

-- 启用详细查询日志（记录所有查询）
SET send_logs_level = 'trace';  -- 或 'debug'（根据需求调整）
```

![image-20250726133208480](C:\Users\zhang\AppData\Roaming\Typora\typora-user-images\image-20250726133208480.png)

##### **3.3 验证日志上报**

```
-- 手动执行一条查询（以 user1 身份）
clickhouse-client --host 127.0.0.1 --port 9000 --user user1 --password wzw123456 \
  --query "SELECT 1 AS test";

-- 查看分布式日志（node1 上执行）
SELECT * FROM system.query_log_distributed WHERE user = 'user1' LIMIT 1;
```

------

![image-20250726133501267](C:\Users\zhang\AppData\Roaming\Typora\typora-user-images\image-20250726133501267.png)

#### **步骤 4：安装和配置 Grafana**

**目标**：安装 Grafana，配置 ClickHouse 数据源，并创建 QPS 监控仪表盘。

##### 4.1 Docker运行 Grafana

```sql
# 拉取最新 Grafana 镜像
docker pull grafana/grafana:10.2.2

# 创建数据持久化目录
mkdir -p /docker/grafana/{conf,data,log}

# 修改目录所有者（假设容器内 Grafana 运行用户为 grafana）
sudo chown -R 472:472 /var/lib/grafana/conf
sudo chown -R 472:472 /var/lib/grafana/data
sudo chown -R 472:472 /var/lib/grafana/log
sudo chown -R 472:472 /etc/grafana/grafana.ini
# 修改目录权限（确保可读写）
sudo chmod -R 755 /var/lib/grafana/conf
sudo chmod -R 755 /var/lib/grafana/data
sudo chmod -R 755 /var/lib/grafana/log
sudo chmod -R 755 /etc/grafana/grafana.ini

# 启动容器（挂载配置、数据、日志目录）
docker run -d \
  --name grafana \
  -p 3000:3000 \
  -v /var/lib/grafana/conf:/etc/grafana \
  -v /var/lib/grafana/data:/var/lib/grafana \
  -v /var/lib/grafana/log:/var/log/grafana \
  -e GF_SECURITY_ADMIN_USER=admin \
  -e GF_SECURITY_ADMIN_PASSWORD=admin \
  grafana/grafana:10.2.2
```

##### 4.2 配置clickhouse数据源

```sql
# 创建数据源配置目录
mkdir -p /docker/grafana/conf/provisioning/datasources

# 编写 ClickHouse 数据源配置（与原配置等效）
cat > /docker/grafana/conf/provisioning/datasources/clickhouse.yaml << EOF
apiVersion: 1
datasources:
  - name: ClickHouse-Cluster
    type: vertamedia-clickhouse-datasource
    access: proxy
    url: http://clickhouse:8123  # Docker 网络中 ClickHouse 服务名
    database: system
    user: default
    password: StrongPassword123!
    jsonData:
      defaultDatabase: system
      usePOST: true
    version: 1
    editable: true
EOF
```















##### **4.1 安装 Grafana**

```
# 添加 Grafana 源
sudo apt install -y apt-transport-https software-properties-common
wget -q -O - https://packages.grafana.com/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/grafana.gpg] https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list > /dev/null
sudo apt update
sudo apt install -y grafana

# 启动并启用 Grafana
sudo systemctl enable --now grafana-server
```

##### **4.2 配置 ClickHouse 数据源**

Grafana 需要通过 HTTP 接口连接 ClickHouse，使用 `vertamedia-clickhouse-datasource` 插件（已内置）。

```
# 创建数据源配置文件（JSON 格式）
sudo mkdir -p /etc/grafana/provisioning/datasources
cat > /etc/grafana/provisioning/datasources/clickhouse.yaml << EOF
apiVersion: 1
datasources:
  - name: ClickHouse-Cluster
    type: vertamedia-clickhouse-datasource
    access: proxy
    url: http://127.0.0.1:8123  # ClickHouse HTTP 端口（node1 映射到 8123）
    database: system
    user: default  # 使用默认用户（或 admin）
    password: StrongPassword123!
    jsonData:
      defaultDatabase: system
      usePOST: true  # 推荐使用 POST 发送查询
      useYandexCloudAuthorization: false
    version: 1
    editable: true
EOF

# 重启 Grafana 使配置生效
sudo systemctl restart grafana-server
```

##### **4.3 创建 QPS 监控仪表盘**

通过 JSON 文件定义仪表盘，展示各用户的 QPS（每秒查询数）。

```
# 创建仪表盘目录
sudo mkdir -p /etc/grafana/provisioning/dashboards
sudo chown grafana:grafana /etc/grafana/provisioning/dashboards

# 定义仪表盘 JSON（user_qps.json）
cat > /etc/grafana/provisioning/dashboards/user_qps.json << EOF
{
  "dashboard": {
    "title": "ClickHouse User QPS Monitoring",
    "panels": [
      {
        "type": "graph",
        "title": "QPS by User",
        "datasource": "ClickHouse-Cluster",
        "gridPos": { "x": 0, "y": 0, "w": 24, "h": 8 },
        "targets": [
          {
            "rawSql": "SELECT\n  toStartOfMinute(event_time) AS time,\n  user,\n  count() AS qps\nFROM system.query_log_distributed\nWHERE type = 'QueryFinish'\nGROUP BY time, user\nORDER BY time",
            "format": "time_series",
            "refId": "A"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "color": { "mode": "palette-classic" },
            "custom": { "axisPlacement": "auto", "lineWidth": 2 }
          }
        },
        "options": {
          "legend": { "displayMode": "table", "placement": "bottom", "showLegend": true }
        }
      }
    ],
    "templating": {
      "list": [
        {
          "name": "user",
          "type": "query",
          "datasource": "ClickHouse-Cluster",
          "query": "SELECT DISTINCT user FROM system.query_log_distributed WHERE user != ''",
          "refresh": 1,
          "multi": true,
          "includeAll": true
        }
      ]
    },
    "time": { "from": "now-1h", "to": "now" },
    "timezone": "browser",
    "refresh": "10s"
  },
  "overwrite": true
}
EOF

# 重启 Grafana 使仪表盘生效
sudo systemctl restart grafana-server
```

##### **4.4 访问 Grafana 仪表盘**

```
# 查看 Grafana 访问地址（默认端口 3000）
echo "Grafana 地址: http://$(hostname -I | awk '{print $1}'):3000"

# 初始账号密码：admin/admin（首次登录需修改）
```

------

#### **步骤 5：编写模拟请求脚本**

**目标**：生成多用户随机查询，模拟真实流量，触发 QueryLog 上报。

```
# 创建脚本文件
cat > simulate_clickhouse_requests.sh << 'EOF'
#!/bin/bash

# ClickHouse 节点信息（映射到本地的端口）
NODES=(
  "127.0.0.1:9000 user1 user1_pass"  # node1 映射到 9000
  "127.0.0.1:9001 user2 user2_pass"  # node2 映射到 9001
  "127.0.0.1:9002 user3 user3_pass"  # node3 映射到 9002
)

# 查询模板（随机选择）
QUERIES=(
  "SELECT 1 AS test_value"
  "SELECT now() AS current_time"
  "SELECT count() FROM system.tables"
  "SELECT version()"
  "SELECT database FROM system.tables LIMIT 5"
  "SELECT user FROM system.query_log LIMIT 3"  # 注意：避免查询自身日志导致循环
)

# 无限循环发送请求
while true; do
  # 随机选择节点和用户
  NODE_INFO=${NODES[$((RANDOM % ${#NODES[@]}))]}
  IFS=' ' read -r HOST PORT USER PASS <<< "$NODE_INFO"
  
  # 随机选择查询
  QUERY=${QUERIES[$((RANDOM % ${#QUERIES[@]}))]}
  
  # 发送查询（静默模式，不输出结果）
  clickhouse-client \
    --host "$HOST" \
    --port "$PORT" \
    --user "$USER" \
    --password "$PASS" \
    --query "$QUERY" > /dev/null 2>&1
  
  # 随机延迟 0.1-0.9 秒（模拟真实用户间隔）
  SLEEP_TIME=$((RANDOM % 9 + 1))
  sleep 0.$SLEEP_TIME
done
EOF

# 赋予脚本执行权限
chmod +x simulate_clickhouse_requests.sh

# 后台启动脚本（避免阻塞终端）
nohup ./simulate_clickhouse_requests.sh > /dev/null 2>&1 &
```

------

#### **步骤 6：验证完整流程**

**目标**：确认所有组件正常工作，Grafana 能实时展示 QPS。

##### **6.1 检查容器状态**

```
# 查看所有容器是否运行
sudo docker ps | grep -E 'zookeeper|clickhouse'

# 预期输出应包含 zookeeper-node1/2/3 和 clickhouse-node1/2/3
```

##### **6.2 验证 ClickHouse 集群**

```
# 连接到 node1（使用 admin 用户）
clickhouse-client --host 127.0.0.1 --port 9000 --user admin --password AdminStrongPassword!

-- 查看集群节点
SELECT * FROM system.clusters WHERE cluster = 'clickhouse_cluster';

-- 查看最近 10 条查询日志（验证上报）
SELECT * FROM system.query_log_distributed ORDER BY event_time DESC LIMIT 10;
```

##### **6.3 访问 Grafana 仪表盘**

1. 打开浏览器，访问 `http://<服务器IP>:3000`。
2. 登录 Grafana（初始账号：admin/admin，首次登录需修改密码）。
3. 导航到 "ClickHouse User QPS Monitoring" 仪表盘，应看到 `user1`/`user2`/`user3` 的实时 QPS 曲线。

##### **6.4 验证模拟请求**

```
# 查看脚本是否在后台运行
ps aux | grep simulate_clickhouse_requests.sh

# 查看 ClickHouse 负载（可选）
sudo docker exec clickhouse-node1 top
```

------

### **常见问题排查**

1. **ZooKeeper 集群无法启动**：
   - 检查端口是否冲突（2181/2888/3888 需未被占用）。
   - 确保 `ZOO_SERVERS` 配置中的主机名与 Docker 内部主机名一致（`zookeeper-node1` 等）。
2. **ClickHouse 节点无法连接 ZooKeeper**：
   - 检查 `config.xml` 中 `zookeeper.node.host` 是否为 ZooKeeper 节点的 Docker 内部主机名（如 `zookeeper-node1`）。
   - 确保 ZooKeeper 集群形成法定人数（至少 3 节点）。
3. **Grafana 无法连接 ClickHouse**：
   - 检查 `clickhouse.yaml` 中的 `url` 是否为 ClickHouse 节点的 HTTP 端口（如 `http://127.0.0.1:8123`）。
   - 确认 `user` 和 `password` 与 ClickHouse 用户配置一致。
4. **QueryLog 未上报**：
   - 检查 `send_logs_level` 是否设置为 `trace` 或 `debug`。
   - 确保 `system.query_log_distributed` 表已创建（`ON CLUSTER` 会自动同步到所有节点）。

------

通过以上步骤，您已在单台 Ubuntu 服务器上完成了 ClickHouse 集群、ZooKeeper 集群和 Grafana 的部署，并实现了多用户 QPS 监控。