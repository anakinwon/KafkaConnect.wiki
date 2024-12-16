Welcome to the KafkaConnect wiki!

1. Debuzium CDC Source Connector for MSSQL-Server
- mssql_cdc_oc_source_01.json
```
{
    "name": "mssql_cdc_oc_source_01",
    "config": {
        "connector.class": "io.debezium.connector.sqlserver.SqlServerConnector",
        "tasks.max": 1,
        "database.hostname": "***.***.***.***",
        "database.port": "1433",
        "database.user": "login_id",
        "database.password": "password",
        "database.dbname": "DB_NAME",
        "table.include.list": "dbo.TABLE1,dbo.TABLE2,dbo.TABLE3",
        "database.server.name": "DATABASE__NAME",
        "database.history.kafka.bootstrap.servers": "192.168.56.101:9092",
        "database.history.kafka.topic": "schema-changes.topic.name",

        "transforms": "unwrap",
        "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
        "transforms.unwrap.drop.tombstones": false,
        "transforms.unwrap.delete.handling.mode": "rewrite",
        "transforms.unwrap.add.fields": "source.name",
        "transforms.unwrap.add.fields.prefix": "",

        "time.precision.mode": "connect",
        "database.connectionTimezone": "Asia/Seoul",

        "transforms": "unwrap",
        "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
        "transforms.unwrap.drop.tombstones": "false"
    }
}
```


2. JDBC Sink Connector for MSSQL-Server
- mssql_jdbc_oc_sink_adm_alrm_msg_01.json
```
{
    "name": "mssql_jdbc_oc_sink_adm_alrm_msg_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=TestDB",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "kdnavien.dbo.TOPIC_NAME",
        "table.name.format": "TABLE_NAME",
        "pk.fields": "PK_COLOMN",
        "fields.whitelist": "COL1, COL2,COL3",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,
        "db.timezone": "Asia/Seoul",
        "transforms": "convertTS",
        "transforms.convertTS.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
        "transforms.convertTS.field": "CREAT_DTM",
        "transforms.convertTS.format": "yyyy-MM-dd'T'HH:mm:ss'Z'",
        "transforms.convertTS.target.type": "Timestamp"
    }
}
```


