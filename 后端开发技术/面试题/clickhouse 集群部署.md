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

```sql
# 安装 clickhouse
sudo docker pull --disable-content-trust clickhouse/clickhouse-server:23.11.4

# 节点1（监听 9000 -> 127.0.0.1:9000）
docker run -d --name clickhouse-node1 --network clickhouse-zk-net -p 9000:9000 -p 8123:8123 -v /var/lib/clickhouse-node1:/var/lib/clickhouse clickhouse/clickhouse-server

docker run -d --name clickhouse-node1 --network clickhouse-zk-net -p 9000:9000 -p 8123:8123 -v /var/lib/clickhouse-node1:/var/lib/clickhouse -v /etc/clickhouse-server1:/etc/clickhouse-server clickhouse/clickhouse-server
# 节点2（监听 9001 -> 127.0.0.1:9001）
docker run -d --name clickhouse-node2 --network clickhouse-zk-net -p 9001:9000 -p 8124:8123 -v /var/lib/clickhouse-node2:/var/lib/clickhouse clickhouse/clickhouse-server

docker run -d --name clickhouse-node2 --network clickhouse-zk-net -p 9001:9000 -p 8124:8123 -v /var/lib/clickhouse-node2:/var/lib/clickhouse -v /etc/clickhouse-server2:/etc/clickhouse-server clickhouse/clickhouse-server

# 节点3（监听 9002 -> 127.0.0.1:9002）
docker run -d --name clickhouse-node3 --network clickhouse-zk-net -p 9002:9000 -p 8125:8123 -v /var/lib/clickhouse-node3:/var/lib/clickhouse clickhouse/clickhouse-server

docker run -d --name clickhouse-node3 --network clickhouse-zk-net -p 9002:9000 -p 8125:8123 \
-v /etc/clickhouse-server3/config.xml:/etc/clickhouse-server/config.xml \
-v /etc/clickhouse-server3user/users.xml:/etc/clickhouse-server/users.xml \
-v /etc/clickhouse-server3user/log:/var/log/clickhouse-server \
-v /etc/clickhouse-server3user/data:/var/lib/clickhouse/ \
clickhouse/clickhouse-server




```

##### **2.2 配置 ClickHouse 集群**

```java
-clickhouse-server
  -- users.xml
  -- config.xml
	-- config.d
  		---cluster.xml
  		---docker_related_config.xml
	-- users.d
```

文件`/etc/clickhouse-server/config.xml`

```xml
<clickhouse>
    <logger>
        <level>trace</level>
        <log>/var/log/clickhouse-server/clickhouse-server.log</log>
        <errorlog>/var/log/clickhouse-server/clickhouse-server.err.log</errorlog>
        <size>1000M</size>
        <count>10</count>
        <url_scheme_mappers>
            <s3>
                <to>https://{bucket}.s3.amazonaws.com</to>
            </s3>
            <gs>
                <to>https://storage.googleapis.com/{bucket}</to>
            </gs>
            <oss>
                <to>https://{bucket}.oss.aliyuncs.com</to>
            </oss>
        </url_scheme_mappers>

        <http_options_response>
            <header>
                <name>Access-Control-Allow-Origin</name>
                <value>*</value>
            </header>
            <header>
                <name>Access-Control-Allow-Headers</name>
                <value>origin, x-requested-with, x-clickhouse-format, x-clickhouse-user, x-clickhouse-key, Authorization</value>
            </header>
            <header>
                <name>Access-Control-Allow-Methods</name>
                <value>POST, GET, OPTIONS</value>
            </header>
            <header>
                <name>Access-Control-Max-Age</name>
                <value>86400</value>
            </header>
        </http_options_response>
        <http_port>8123</http_port>
        <tcp_port>9000</tcp_port>
        <mysql_port>9004</mysql_port>
        <postgresql_port>9005</postgresql_port>
        <interserver_http_port>9009</interserver_http_port>
        <ssh_server>    
        </ssh_server>
        <keep_alive_timeout>10</keep_alive_timeout>

    
        <grpc>
            <enable_ssl>false</enable_ssl>
            <ssl_cert_file>/path/to/ssl_cert_file</ssl_cert_file>
            <ssl_key_file>/path/to/ssl_key_file</ssl_key_file>
            <ssl_require_client_auth>false</ssl_require_client_auth>
            <ssl_ca_cert_file>/path/to/ssl_ca_cert_file</ssl_ca_cert_file>
            <transport_compression_type>none</transport_compression_type>
            <transport_compression_level>0</transport_compression_level>
            <max_send_message_size>-1</max_send_message_size>
            <max_receive_message_size>-1</max_receive_message_size>
            <verbose_logs>false</verbose_logs>
        </grpc>


        <openSSL>
            <server> 
                <verificationMode>none</verificationMode>
                <loadDefaultCAFile>true</loadDefaultCAFile>
                <cacheSessions>true</cacheSessions>
                <disableProtocols>sslv2,sslv3</disableProtocols>
                <preferServerCiphers>true</preferServerCiphers>
                <invalidCertificateHandler>
                    <name>RejectCertificateHandler</name>
                </invalidCertificateHandler>
            </server>

            <client> 
                <loadDefaultCAFile>true</loadDefaultCAFile>
                <cacheSessions>true</cacheSessions>
                <disableProtocols>sslv2,sslv3</disableProtocols>
                <preferServerCiphers>true</preferServerCiphers>
                <!-- Use for self-signed: <verificationMode>none</verificationMode> -->
                <invalidCertificateHandler>
                    <!-- Use for self-signed: <name>AcceptCertificateHandler</name> -->
                    <name>RejectCertificateHandler</name>
                </invalidCertificateHandler>
            </client>
        </openSSL>

    <concurrent_threads_soft_limit_num>0</concurrent_threads_soft_limit_num>
    <concurrent_threads_soft_limit_ratio_to_cores>2</concurrent_threads_soft_limit_ratio_to_cores>
    <concurrent_threads_scheduler>fair_round_robin</concurrent_threads_scheduler>
    <max_concurrent_queries>1000</max_concurrent_queries>

    
    <max_server_memory_usage>0</max_server_memory_usage>

    <max_thread_pool_size>10000</max_thread_pool_size>

    <async_load_databases>true</async_load_databases>

    <max_server_memory_usage_to_ram_ratio>0.9</max_server_memory_usage_to_ram_ratio>

    
    <total_memory_profiler_step>4194304</total_memory_profiler_step>

    
    <total_memory_tracker_sample_probability>0</total_memory_tracker_sample_probability>

    
    <uncompressed_cache_size>8589934592</uncompressed_cache_size>

    
    <query_condition_cache_size>106700800</query_condition_cache_size>

    
    <custom_cached_disks_base_directory>/var/lib/clickhouse/caches/</custom_cached_disks_base_directory>

    <validate_tcp_client_information>false</validate_tcp_client_information>

    <!-- Path to data directory, with trailing slash. -->
    <path>/var/lib/clickhouse/</path>

   
    <!-- Path to temporary data for processing heavy queries. -->
    <tmp_path>/var/lib/clickhouse/tmp/</tmp_path>

    <!-- Disable AuthType plaintext_password and no_password for ACL. -->
    <allow_plaintext_password>1</allow_plaintext_password>
    <allow_no_password>1</allow_no_password>
    <allow_implicit_no_password>1</allow_implicit_no_password>

    <!-- Work factor for bcrypt_password authentication type-->
    <bcrypt_workfactor>12</bcrypt_workfactor>

    

    <!-- Directory with user provided files that are accessible by 'file' table function. -->
    <user_files_path>/var/lib/clickhouse/user_files/</user_files_path>

    <ldap_servers>
        
    </ldap_servers>
    <user_directories>
        <users_xml>
            <path>users.xml</path>
        </users_xml>
        <local_directory>
            <path>/var/lib/clickhouse/access/</path>
        </local_directory>
    </user_directories>

    <access_control_improvements>
        <users_without_row_policies_can_read_rows>true</users_without_row_policies_can_read_rows>
        <on_cluster_queries_require_cluster_grant>true</on_cluster_queries_require_cluster_grant>
        <select_from_system_db_requires_grant>true</select_from_system_db_requires_grant>
    <select_from_information_schema_requires_grant>true</select_from_information_schema_requires_grant>
        <settings_constraints_replace_previous>true</settings_constraints_replace_previous>
        <table_engines_require_grant>false</table_engines_require_grant>
        	       <role_cache_expiration_time_seconds>600</role_cache_expiration_time_seconds>
    </access_control_improvements>

    <!-- Default profile of settings. -->
    <default_profile>default</default_profile>
    <custom_settings_prefixes>SQL_</custom_settings_prefixes>
    <default_database>default</default_database>
    <mlock_executable>true</mlock_executable>
    <remap_executable>false</remap_executable>

    <![CDATA[
         Uncomment below in order to use JDBC table engine and function.

         To install and run JDBC bridge in background:
         * [Debian/Ubuntu]
           export MVN_URL=https://repo1.maven.org/maven2/com/clickhouse/clickhouse-jdbc-bridge/
           export PKG_VER=$(curl -sL $MVN_URL/maven-metadata.xml | grep '<release>' | sed -e 's|.*>\(.*\)<.*|\1|')
           wget https://github.com/ClickHouse/clickhouse-jdbc-bridge/releases/download/v$PKG_VER/clickhouse-jdbc-bridge_$PKG_VER-1_all.deb
           apt install --no-install-recommends -f ./clickhouse-jdbc-bridge_$PKG_VER-1_all.deb
           clickhouse-jdbc-bridge &

         * [CentOS/RHEL]
           export MVN_URL=https://repo1.maven.org/maven2/com/clickhouse/clickhouse-jdbc-bridge/
           export PKG_VER=$(curl -sL $MVN_URL/maven-metadata.xml | grep '<release>' | sed -e 's|.*>\(.*\)<.*|\1|')
           wget https://github.com/ClickHouse/clickhouse-jdbc-bridge/releases/download/v$PKG_VER/clickhouse-jdbc-bridge-$PKG_VER-1.noarch.rpm
           yum localinstall -y clickhouse-jdbc-bridge-$PKG_VER-1.noarch.rpm
           clickhouse-jdbc-bridge &

         Please refer to https://github.com/ClickHouse/clickhouse-jdbc-bridge#usage for more information.
    ]]>
    
    <remote_servers>
        <!-- Test only shard config for testing distributed storage -->
        <default>
            <shard>
                <replica>
                    <host>localhost</host>
                    <port>9000</port>
                </replica>
            </shard>
        </default>
    </remote_servers>




    <!-- Reloading interval for embedded dictionaries, in seconds. Default: 3600. -->
    <builtin_dictionaries_reload_interval>3600</builtin_dictionaries_reload_interval>

    <!-- Maximum session timeout, in seconds. Default: 3600. -->
    <max_session_timeout>3600</max_session_timeout>

    <!-- Default session timeout, in seconds. Default: 60. -->
    <default_session_timeout>60</default_session_timeout>

    <query_log>
        
        <database>system</database>
        <table>query_log</table>
        
        <partition_by>toYYYYMM(event_date)</partition_by>
       
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <!-- Maximal size in lines for the logs. When non-flushed logs amount reaches max_size, logs dumped to the disk. -->
        <max_size_rows>1048576</max_size_rows>
        <!-- Pre-allocated size in lines for the logs. -->
        <reserved_size_rows>8192</reserved_size_rows>
        <!-- Lines amount threshold, reaching it launches flushing logs to the disk in background. -->
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <!-- Indication whether logs should be dumped to the disk in case of a crash -->
        <flush_on_crash>false</flush_on_crash>

        <!-- example of using a different storage policy for a system table -->
        <!-- storage_policy>local_ssd</storage_policy -->
    </query_log>

    <!-- Trace log. Stores stack traces collected by query profilers.
         See query_profiler_real_time_period_ns and query_profiler_cpu_time_period_ns settings. -->
    <trace_log>
        <database>system</database>
        <table>trace_log</table>

        <partition_by>toYYYYMM(event_date)</partition_by>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <!-- Indication whether logs should be dumped to the disk in case of a crash -->
        <flush_on_crash>false</flush_on_crash>
        <symbolize>true</symbolize>
    </trace_log>

    <!-- Query thread log. Has information about all threads participated in query execution.
         Used only for queries with setting log_query_threads = 1. -->
    <query_thread_log>
        <database>system</database>
        <table>query_thread_log</table>
        <partition_by>toYYYYMM(event_date)</partition_by>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <flush_on_crash>false</flush_on_crash>
    </query_thread_log>

    <!-- Query views log. Has information about all dependent views associated with a query.
         Used only for queries with setting log_query_views = 1. -->
    <query_views_log>
        <database>system</database>
        <table>query_views_log</table>
        <partition_by>toYYYYMM(event_date)</partition_by>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
    </query_views_log>

    <!-- Part log contains information about all actions with parts in MergeTree tables (creation, deletion, merges, downloads). -->
    <part_log>
        <database>system</database>
        <table>part_log</table>
        <partition_by>toYYYYMM(event_date)</partition_by>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <flush_on_crash>false</flush_on_crash>
    </part_log>


    <text_log>
        <database>system</database>
        <table>text_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <flush_on_crash>false</flush_on_crash>
        <level>trace</level>
    </text_log>

    <!-- Metric log contains rows with current values of ProfileEvents, CurrentMetrics collected with "collect_interval_milliseconds" interval. -->
    <metric_log>
        <database>system</database>
        <table>metric_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <collect_interval_milliseconds>1000</collect_interval_milliseconds>
        <flush_on_crash>false</flush_on_crash>
    </metric_log>

    <latency_log>
        <database>system</database>
        <table>latency_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <collect_interval_milliseconds>1000</collect_interval_milliseconds>
        <flush_on_crash>false</flush_on_crash>
    </latency_log>

    <error_log>
        <database>system</database>
        <table>error_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <collect_interval_milliseconds>1000</collect_interval_milliseconds>
        <flush_on_crash>false</flush_on_crash>
    </error_log>

    <query_metric_log>
        <database>system</database>
        <table>query_metric_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <collect_interval_milliseconds>1000</collect_interval_milliseconds>
        <flush_on_crash>false</flush_on_crash>
    </query_metric_log>

    <asynchronous_metric_log>
        <database>system</database>
        <table>asynchronous_metric_log</table>
        <flush_interval_milliseconds>7000</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <flush_on_crash>false</flush_on_crash>
    </asynchronous_metric_log>

    <opentelemetry_span_log>

        <engine>
            engine MergeTree
            partition by toYYYYMM(finish_date)
            order by (finish_date, finish_time_us)
        </engine>
        <database>system</database>
        <table>opentelemetry_span_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <flush_on_crash>false</flush_on_crash>
    </opentelemetry_span_log>


    <crash_log>
        <database>system</database>
        <table>crash_log</table>

        <partition_by />
        <flush_interval_milliseconds>1000</flush_interval_milliseconds>
        <max_size_rows>1024</max_size_rows>
        <reserved_size_rows>1024</reserved_size_rows>
        <buffer_size_rows_flush_threshold>512</buffer_size_rows_flush_threshold>
        <flush_on_crash>true</flush_on_crash>
    </crash_log>


    <processors_profile_log>
        <database>system</database>
        <table>processors_profile_log</table>

        <partition_by>toYYYYMM(event_date)</partition_by>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <flush_on_crash>false</flush_on_crash>
        <ttl>event_date + INTERVAL 30 DAY DELETE</ttl>
    </processors_profile_log>

    <asynchronous_insert_log>
        <database>system</database>
        <table>asynchronous_insert_log</table>

        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <flush_on_crash>false</flush_on_crash>
        <partition_by>event_date</partition_by>
        <ttl>event_date + INTERVAL 3 DAY</ttl>
    </asynchronous_insert_log>


    <backup_log>
        <database>system</database>
        <table>backup_log</table>
        <partition_by>toYYYYMM(event_date)</partition_by>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
    </backup_log>

    <!-- Storage S3Queue log.
    -->
    <s3queue_log>
        <database>system</database>
        <table>s3queue_log</table>
        <partition_by>toYYYYMM(event_date)</partition_by>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
    </s3queue_log>


    <blob_storage_log>
        <database>system</database>
        <table>blob_storage_log</table>
        <partition_by>toYYYYMM(event_date)</partition_by>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <ttl>event_date + INTERVAL 30 DAY</ttl>
    </blob_storage_log>



    <top_level_domains_lists>

    </top_level_domains_lists>


    <dictionaries_config>*_dictionary.*ml</dictionaries_config>


    <dictionaries_lazy_load>true</dictionaries_lazy_load>


    <wait_dictionaries_load_at_startup>true</wait_dictionaries_load_at_startup>

    <!-- Configuration of user defined executable functions -->
    <user_defined_executable_functions_config>*_function.*ml</user_defined_executable_functions_config>

   
    <encryption_codecs>
        
    </encryption_codecs>


    <distributed_ddl>
        <!-- Path in ZooKeeper to queue with DDL queries -->
        <path>/clickhouse/task_queue/ddl</path>
        <!-- Path in ZooKeeper to store running DDL hosts -->
        <replicas_path>/clickhouse/task_queue/replicas</replicas_path>       
    </distributed_ddl>


    <graphite_rollup_example>
        <pattern>
            <regexp>click_cost</regexp>
            <function>any</function>
            <retention>
                <age>0</age>
                <precision>3600</precision>
            </retention>
            <retention>
                <age>86400</age>
                <precision>60</precision>
            </retention>
        </pattern>
        <default>
            <function>max</function>
            <retention>
                <age>0</age>
                <precision>60</precision>
            </retention>
            <retention>
                <age>3600</age>
                <precision>300</precision>
            </retention>
            <retention>
                <age>86400</age>
                <precision>3600</precision>
            </retention>
        </default>
    </graphite_rollup_example>


    <format_schema_path>/var/lib/clickhouse/format_schemas/</format_schema_path>


    <google_protos_path>/usr/share/clickhouse/protos/</google_protos_path>

    

    <send_crash_reports>
        <enabled>true</enabled>
        <send_logical_errors>true</send_logical_errors>
        <endpoint>https://crash.clickhouse.com/</endpoint>
    </send_crash_reports>

    
    <backups>
        <allowed_path>backups</allowed_path>

        <!-- If the BACKUP command fails and this setting is true then the files
             copied before the failure will be removed automatically.
        -->
        <remove_backup_files_after_failure>true</remove_backup_files_after_failure>
    </backups>
</clickhouse>

```

```xml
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
            <password>wzw123456</password> 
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

            <grants>
                <query>GRANT ALL ON *.*</query>
            </grants>
        </default>
      	<admin>
            <password>wzw123456</password> 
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

            <grants>
                <query>GRANT ALL ON *.*</query>
            </grants>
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
            <password>StrongPassword123!</password>  <!-- Grafana 数据源密码 -->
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
clickhouse-client --host 127.0.0.1 --port 9000 --user default --password StrongPassword123!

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
clickhouse-client --host 127.0.0.1 --port 9000 --user default --password StrongPassword123!

-- 创建管理员用户（可选，用于管理）
CREATE USER admin IDENTIFIED WITH sha256_password BY 'AdminStrongPassword!';
GRANT ALL ON *.* TO admin WITH GRANT OPTION;

-- 创建测试用户（user1/user2/user3）
CREATE USER user1 IDENTIFIED WITH sha256_password BY 'user1_pass';
CREATE USER user2 IDENTIFIED WITH sha256_password BY 'user2_pass';
CREATE USER user3 IDENTIFIED WITH sha256_password BY 'user3_pass';

-- 授予用户查询 system.query_log_distributed 的权限（后续上报日志需要）
GRANT SELECT ON system.query_log_distributed TO user1, user2, user3;
```

##### **3.2 配置分布式查询日志**

ClickHouse 默认记录本地查询日志，需将其转换为分布式表，以便汇总所有节点的日志。

```
-- 在 node1 上执行（集群配置会自动同步到其他节点）
CREATE TABLE system.query_log_distributed ON CLUSTER clickhouse_cluster
ENGINE = Distributed(clickhouse_cluster, system, query_log);

-- 启用详细查询日志（记录所有查询）
SET send_logs_level = 'trace';  -- 或 'debug'（根据需求调整）
```

##### **3.3 验证日志上报**

```
-- 手动执行一条查询（以 user1 身份）
clickhouse-client --host 127.0.0.1 --port 9000 --user user1 --password user1_pass \
  --query "SELECT 1 AS test";

-- 查看分布式日志（node1 上执行）
SELECT * FROM system.query_log_distributed WHERE user = 'user1' LIMIT 1;
```

------

#### **步骤 4：安装和配置 Grafana**

**目标**：安装 Grafana，配置 ClickHouse 数据源，并创建 QPS 监控仪表盘。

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