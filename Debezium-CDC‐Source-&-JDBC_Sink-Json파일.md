# [MS-SQL]

## <CDC-Source>

### 1. mysql_cdc_source_oc.json
```
{
    "name": "mysql_cdc_source_oc",
    "config": {
        "connector.class": "io.debezium.connector.mysql.MySqlConnector",
        "tasks.max": "1",
        "database.hostname": "localhost",
        "database.port": "3306",
        "database.user": "connect_dev",
        "database.password": "1111",
        "database.server.id": "10001",
        "database.server.name": "mysql01",
        "database.include.list": "oc",
        "table.include.list": "oc.customers, oc.products, oc.orders, oc.order_items",
        "database.history.kafka.bootstrap.servers": "localhost:9092",
        "database.history.kafka.topic": "schema-changes.mysql.oc",

        "database.allowPublicKeyRetrieval": "true",

        "time.precision.mode": "connect",
        "database.connectionTimeZone": "Asia/Seoul",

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


## <JDBC-Sink>
### 1. mssql_jdbc_sink_oc_customers.json
```
{
    "name": "mssql_jdbc_sink_oc_customers",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",

        "topics": "mysql01.oc.customers",
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=oc_sink",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "topics": "mysql01_oc_customers",
        "table.name.format": "customers_sink",
        "pk.fields": "customer_id",
        "fields.whitelist": "customer_id,email_address,full_name",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "pk.mode": "record_key",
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

### 2. mssql_jdbc_sink_oc_products_sink.json
```
{
    "name": "mssql_jdbc_sink_oc_products_sink",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",

        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=oc_sink",
        "connection.user": "sa",
        "connection.password": "SQL_server",

        "topics": "mysql01_oc_products",
        "table.name.format": "products_sink",
        "pk.fields": "product_id",
        "fields.whitelist": "product_id,product_name,product_category,unit_price",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "pk.mode": "record_key",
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


### 3. mssql_jdbc_sink_oc_orders_sink.json
```
{
    "name": "mssql_jdbc_sink_oc_orders_sink",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",

        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=oc_sink",
        "connection.user": "sa",
        "connection.password": "SQL_server",

        "topics": "mysql01_oc_orders",
        "table.name.format": "orders_sink",
        "pk.fields": "order_id",
        "fields.whitelist": "order_id,order_datetime,customer_id,order_status,store_id",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "pk.mode": "record_key",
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

### 4. mssql_jdbc_sink_oc_order_items_sink.json
```
{
    "name": "mssql_jdbc_sink_oc_order_items_sink",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",

        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=oc_sink",
        "connection.user": "sa",
        "connection.password": "SQL_server",

        "topics": "mysql01_oc_order_items",
        "table.name.format": "order_items_sink",
        "pk.fields": "order_id,line_item_id",
        "fields.whitelist": "order_id,line_item_id,product_id,unit_price,quantity",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "pk.mode": "record_key",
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
