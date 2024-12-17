Welcome to the KafkaConnect wiki!

0. Schema-Registry & Avro 적용
   - Schema-Registry 는 connect 보다 먼저 실행할 것,
```bash
vi 04.SCM.sh
$CONFLUENT_HOME/bin/schema-registry-start $CONFLUENT_HOME/etc/schema-registry/schema-registry.properties
```


1. Debuzium CDC Source Connector for MSSQL-Server
   = DB1 to Kafka1
- mssql_cdc_TestDB_source_01.json
```
{
    "name": "mssql_cdc_TestDB_source_01",
    "config": {
        "connector.class": "io.debezium.connector.sqlserver.SqlServerConnector",
        "tasks.max": 1,
        "database.hostname": "ca0ba9701475.database.windows.net",
        "database.port": "1433",
        "database.user": "**********",
        "database.password": "**********",
        "database.dbname": "db_adm",
        "table.include.list": "dbo.ADM_ALRM_MSG,dbo.ADM_ALRM_MSG_HST,dbo.ADM_ALRM_MSG_TMPLAT,dbo.ADM_ALRM_RESULT,dbo.ADM_TRGTER_ALRM_MSG",
        "database.server.name": "kdnavien",
        "database.history.kafka.bootstrap.servers": "192.168.56.101:9092",
        "database.history.kafka.topic": "schema-changes.topic.name",

        "database.allowPublicKeyRetrieval": "true",

        "time.precision.mode": "connect",
        "database.connectionTimeZone": "Asia/Seoul",

        "database.allowPublicKeyRetrieval": "true",

        "key.converter": "org.apache.kafka.connect.json.JsonConverter",
        "value.converter": "org.apache.kafka.connect.json.JsonConverter",

        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081",

        "transforms": "rename_topic, unwrap",
        "transforms.rename_topic.type": "org.apache.kafka.connect.transforms.RegexRouter",
        "transforms.rename_topic.regex": "(.*)\\.(.*)\\.(.*)",
        "transforms.rename_topic.replacement": "$1_$2_$3",
        "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
        "transforms.unwrap.drop.tombstones": "false"
    }
}
```


2. JDBC Sink Connector for MSSQL-Server
   = kafka1 to DB2

2-1. mssql_jdbc_TestDB_sink_adm_alrm_msg_01.json
```
{
    "name": "mssql_jdbc_TestDB_sink_adm_alrm_msg_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=TestDB",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "kdnavien_dbo_ADM_ALRM_MSG",
        "table.name.format": "ADM_ALRM_MSG",
        "pk.fields": "ALRM_NO",
        "fields.whitelist": "ALRM_NO,ALRM_KNCD,MSG_TMPLAT_USE_YN,MSG_TMPLAT_NO,ALRM_SJ_NM,ALRM_CTNTS,ALRM_CYCL_NO,IMDTL_SNDNG_YN,ALRM_TST_YN,BLK_CNT,CRTR_ID,CREAT_DTM,UPUSR_ID,UPDT_DTM",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "order_datetime",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081"
    }
}


```


2-2. mssql_jdbc_TestDB_sink_adm_alrm_msg_hst_01.json
```
{
    "name": "mssql_jdbc_TestDB_sink_adm_alrm_msg_hst_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=TestDB",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "kdnavien_dbo_ADM_ALRM_MSG_HST",
        "table.name.format": "ADM_ALRM_MSG_HST",
        "pk.fields": "ALRM_NO,USR_NO,ALRM_SNDNG_DTM",
        "fields.whitelist": "ALRM_NO,USR_NO,ALRM_SNDNG_DTM,ALRM_SJ_NM,ALRM_CTNTS,ALRM_SNDNG_YN,SNDNG_ERR_NO,SNDNG_ERR_CTNTS,DVC_ID,CRTR_ID,CREAT_DTM,UPUSR_ID,UPDT_DTM",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "CREAT_DTM,UPDT_DTM",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081"
    }
}

```




2-3. mssql_jdbc_TestDB_sink_adm_alrm_result_01.json
```
{
    "name": "mssql_jdbc_TestDB_sink_adm_alrm_result_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=TestDB",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "kdnavien_dbo_ADM_ALRM_RESULT",
        "table.name.format": "ADM_ALRM_RESULT",
        "pk.fields": "ALRM_NO",
        "fields.whitelist": "ALRM_NO,END_YN,ALRM_BGN_DTM,ALRM_END_DTM,TRNSMIS_SUCCES_CNT,TRNSMIS_FAILR_CNT,CRTR_ID,CREAT_DTM,UPUSR_ID,UPDT_DTM",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "CREAT_DTM,UPDT_DTM",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081"
    }
}


```


2-4. mssql_jdbc_TestDB_sink_adm_trgter_alrm_msg_01.json
```
{
    "name": "mssql_jdbc_TestDB_sink_adm_trgter_alrm_msg_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=TestDB",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "kdnavien_dbo_ADM_TRGTER_ALRM_MSG",
        "table.name.format": "ADM_TRGTER_ALRM_MSG",
        "pk.fields": "ALRM_NO,USR_NO",
        "fields.whitelist": "ALRM_NO,USR_NO,ALRM_CTNTS,SNDNG_TGT_YN,SUCCES_ERR_TPCD,DVC_ID,CRTR_ID,CREAT_DTM,UPUSR_ID,UPDT_DTM",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "CREAT_DTM,UPDT_DTM",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081"
    }
}


```

3. DB2 to kafka2
- mssql_cdc_db_adm_source_02.json
```
{
    "name": "mssql_cdc_db_adm_source_02",
    "config": {
        "connector.class": "io.debezium.connector.sqlserver.SqlServerConnector",
        "tasks.max": 1,
        "database.hostname": "192.168.56.101",
        "database.port": "1433",
        "database.user": "sa",
        "database.password": "SQL_server",
        "database.dbname": "TestDB",
        "table.include.list": "dbo.ADM_ALRM_MSG,dbo.ADM_ALRM_MSG_HST,dbo.ADM_ALRM_MSG_TMPLAT,dbo.ADM_ALRM_RESULT,dbo.ADM_TRGTER_ALRM_MSG",
        "database.server.name": "TestDB",
        "database.history.kafka.bootstrap.servers": "192.168.56.101:9092",
        "database.history.kafka.topic": "schema-changes.topic.name",

        "database.allowPublicKeyRetrieval": "true",

        "time.precision.mode": "connect",
        "database.connectionTimeZone": "Asia/Seoul",

        "database.allowPublicKeyRetrieval": "true",

        "key.converter": "org.apache.kafka.connect.json.JsonConverter",
        "value.converter": "org.apache.kafka.connect.json.JsonConverter",

        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081",

        "transforms": "rename_topic, unwrap",
        "transforms.rename_topic.type": "org.apache.kafka.connect.transforms.RegexRouter",
        "transforms.rename_topic.regex": "(.*)\\.(.*)\\.(.*)",
        "transforms.rename_topic.replacement": "$1_$2_$3",
        "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
        "transforms.unwrap.drop.tombstones": "false"
    }
}
```


4. kafka2 to DB3

4.1 adm_alrm_msg
- mssql_jdbc_db_adm_sink_adm_alrm_msg_01.json
```
{
    "name": "mssql_jdbc_db_adm_sink_adm_alrm_msg_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=db_adm",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "TestDB_dbo_ADM_ALRM_MSG",
        "table.name.format": "ADM_ALRM_MSG",
        "pk.fields": "ALRM_NO",
        "fields.whitelist": "ALRM_NO,ALRM_KNCD,MSG_TMPLAT_USE_YN,MSG_TMPLAT_NO,ALRM_SJ_NM,ALRM_CTNTS,ALRM_CYCL_NO,IMDTL_SNDNG_YN,ALRM_TST_YN,BLK_CNT,CRTR_ID,CREAT_DTM,UPUSR_ID,UPDT_DTM",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "CREAT_DTM,UPDT_DTM",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081"
    }
}

```


4.2 adm_alrm_msg_hst
- mssql_jdbc_db_adm_sink_adm_alrm_msg_hst_01.json
```
{
    "name": "mssql_jdbc_db_adm_sink_adm_alrm_msg_hst_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=db_adm",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "TestDB_dbo_ADM_ALRM_MSG_HST",
        "table.name.format": "ADM_ALRM_MSG_HST",
        "pk.fields": "ALRM_NO,USR_NO,ALRM_SNDNG_DTM",
        "fields.whitelist": "ALRM_NO,USR_NO,ALRM_SNDNG_DTM,ALRM_SJ_NM,ALRM_CTNTS,ALRM_SNDNG_YN,SNDNG_ERR_NO,SNDNG_ERR_CTNTS,DVC_ID,CRTR_ID,CREAT_DTM,UPUSR_ID,UPDT_DTM",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "CREAT_DTM,UPDT_DTM",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081"
    }
}
~
```



4.3 adm_alrm_result
- mssql_jdbc_db_adm_sink_adm_alrm_result_01.json
```
{
    "name": "mssql_jdbc_db_adm_sink_adm_alrm_result_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=db_adm",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "TestDB_dbo_ADM_ALRM_RESULT",
        "table.name.format": "ADM_ALRM_RESULT",
        "pk.fields": "ALRM_NO",
        "fields.whitelist": "ALRM_NO,END_YN,ALRM_BGN_DTM,ALRM_END_DTM,TRNSMIS_SUCCES_CNT,TRNSMIS_FAILR_CNT,CRTR_ID,CREAT_DTM,UPUSR_ID,UPDT_DTM",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "CREAT_DTM,UPDT_DTM",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081"
    }
}

```


4.4 adm_alrm_result
- mssql_jdbc_db_adm_sink_adm_alrm_result_01.json
```
{
    "name": "mssql_jdbc_db_adm_sink_adm_alrm_result_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=db_adm",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "TestDB_dbo_ADM_ALRM_RESULT",
        "table.name.format": "ADM_ALRM_RESULT",
        "pk.fields": "ALRM_NO",
        "fields.whitelist": "ALRM_NO,END_YN,ALRM_BGN_DTM,ALRM_END_DTM,TRNSMIS_SUCCES_CNT,TRNSMIS_FAILR_CNT,CRTR_ID,CREAT_DTM,UPUSR_ID,UPDT_DTM",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "CREAT_DTM,UPDT_DTM",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter": "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081"
    }
}
~
```


