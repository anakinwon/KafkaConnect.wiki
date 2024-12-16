Welcome to the KafkaConnect wiki!

1. Debuzium CDC Source Connector for MSSQL-Server
- mssql_cdc_oc_source_04.json
```
{
    "name": "mssql_cdc_oc_source_04",
    "config": {
        "connector.class": "io.debezium.connector.sqlserver.SqlServerConnector",
        "tasks.max": 1,
        "database.hostname": "nahu-krc-dev-sqlmi-db01.ca0ba9701475.database.windows.net",
        "database.port": "1433",
        "database.user": "naviend",
        "database.password": "kdnahuQaz12#wsx!@",
        "database.dbname": "db_adm",
        "table.include.list": "dbo.ADM_ALRM_CYCL,dbo.ADM_ALRM_MSG,dbo.ADM_ALRM_MSG_HST,dbo.ADM_ALRM_MSG_TMPLAT,dbo.ADM_ALRM_RESULT",
        "database.server.name": "kdnavien",
        "database.history.kafka.bootstrap.servers": "192.168.56.101:9092",
        "database.history.kafka.topic": "schema-changes.kdnavien.adm",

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
- mssql_cdc_oc_source_04.json
```
{
    "name": "mssql_jdbc_oc_sink_adm_alrm_msg_03",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=TestDB",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "kdnavien.dbo.ADM_ALRM_MSG",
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
        "transforms.convertTS.target.type": "Timestamp"
    }
}
```


