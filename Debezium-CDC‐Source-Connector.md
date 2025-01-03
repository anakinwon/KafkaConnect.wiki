# Debezium CDC-Source Connector for mssql

<Connector 개별등록 Script>
```
vi RG
/usr/bin/http POST http://localhost:8083/connectors @/home/anakin/connector_configs/jdbc_sink_oc_mssql/$1
```


<Connector 전체등록 Script>
```
vi RUN
RG mssql_jdbc_oc_sink_customers_sink_01.json
RG mssql_jdbc_oc_sink_order_items_sink_01.json
RG mssql_jdbc_oc_sink_orders_sink_01.json
RG mssql_jdbc_oc_sink_products_sink_01.json
```




<Regist Connector>
- mssql_cdc_oc_source_01.json

```
{
  "name": "mssql_cdc_oc_source_01",
  "config": {
    "connector.class": "io.debezium.connector.sqlserver.SqlServerConnector",
    "tasks.max": 1,
    "database.hostname": "192.168.56.101",
    "database.port": "1433",
    "database.user": "sa",
    "database.password": "SQL_server",
    "database.dbname": "oc",
    "table.include.list": "dbo.customers,dbo.products,dbo.orders,dbo.order_items",
    "database.server.name": "oc",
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




# Debezium JDBC-sink Connector for MSSQL

- mssql_jdbc_oc_sink_customers_sink_01.json
```
{
  "name": "mssql_jdbc_oc_sink_customers_sink_01",
  "config": {
    "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
    "tasks.max": 1,
    "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=oc_sink",
    "connection.user": "sa",
    "connection.password": "SQL_server",
    "insert.mode": "upsert",
    "delete.enabled":  true,
    "topics": "oc_dbo_customers",
    "table.name.format": "customers_sink",
    "pk.fields": "customer_id",
    "fields.whitelist": "customer_id,email_address,full_name",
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

- mssql_jdbc_oc_sink_order_items_sink_01.json
```
{
    "name": "mssql_jdbc_oc_sink_order_items_sink_01",
    "config": {
        "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": 1,
        "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=oc_sink",
        "connection.user": "sa",
        "connection.password": "SQL_server",
        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_order_items",
        "table.name.format": "order_items_sink",
        "pk.fields": "order_id,line_item_id",
        "fields.whitelist": "order_id,line_item_id,product_id,unit_price,quantity",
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

- mssql_jdbc_oc_sink_orders_sink_01.json
```
{
  "name": "mssql_jdbc_oc_sink_orders_sink_01",
  "config": {
    "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
    "tasks.max": 1,
    "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=oc_sink",
    "connection.user": "sa",
    "connection.password": "SQL_server",
    "insert.mode": "upsert",
    "delete.enabled":  true,
    "topics": "oc_dbo_orders",
    "table.name.format": "orders_sink",
    "pk.fields": "order_id",
    "fields.whitelist": "order_id,order_datetime,customer_id,order_status,store_id",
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


- mssql_jdbc_oc_sink_products_sink_01.json
```
{
  "name": "mssql_jdbc_oc_sink_products_sink_01",
  "config": {
    "connector.class":  "io.confluent.connect.jdbc.JdbcSinkConnector",
    "tasks.max": 1,
    "connection.url": "jdbc:sqlserver://192.168.56.101;Trusted_connection=yes;databaseName=oc_sink",
    "connection.user": "sa",
    "connection.password": "SQL_server",
    "insert.mode": "upsert",
    "delete.enabled":  true,
    "topics": "oc_dbo_products",
    "table.name.format": "products_sink",
    "pk.fields": "product_id",
    "fields.whitelist": "product_id,product_name,product_category,unit_price",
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

==================================================================================================================================================

# Debezium JDBC-sink Connector for MySQL

- mysql_jdbc_oc_sink_customers_01.json
```
{
    "name": "mysql_jdbc_oc_sink_customers_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:mysql://localhost:3306/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "1111",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_customers",
        "table.name.format": "customers_sink",
        "pk.fields": "customer_id",
        "fields.whitelist": "customer_id,email_address,full_name",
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

- mysql_jdbc_oc_sink_order_items_01.json
```
{
    "name": "mysql_jdbc_oc_sink_order_items_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:mysql://localhost:3306/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "1111",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_order_items",
        "table.name.format": "order_items_sink",
        "pk.fields": "order_id,line_item_id",
        "fields.whitelist": "order_id,line_item_id,product_id,unit_price,quantity",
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

- mysql_jdbc_oc_sink_orders_01.json
```
{
    "name": "mysql_jdbc_oc_sink_orders_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:mysql://localhost:3306/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "1111",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_orders",
        "table.name.format": "orders_sink",
        "pk.fields": "order_id",
        "fields.whitelist": "order_id,order_datetime,customer_id,order_status,store_id",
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

- mysql_jdbc_oc_sink_products_01.json
```
{
    "name": "mysql_jdbc_oc_sink_products_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:mysql://localhost:3306/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "1111",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_products",
        "table.name.format": "products_sink",
        "pk.fields": "product_id",
        "fields.whitelist": "product_id,product_name,product_category,unit_price",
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



==================================================================================================================================================

# Debezium JDBC-sink Connector for PostgreSQL

- postgres_jdbc_oc_sink_customers_01.json
```
{
    "name": "postgres_jdbc_oc_sink_customers_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:postgresql://localhost:5432/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "connect_dev",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_customers",
        "table.name.format": "customers_sink",
        "pk.fields": "customer_id",
        "fields.whitelist": "customer_id,email_address,full_name",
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



- postgres_jdbc_oc_sink_order_items_01.json
```
{
    "name": "postgres_jdbc_oc_sink_order_items_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:postgresql://localhost:5432/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "connect_dev",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_order_items",
        "table.name.format": "order_items_sink",
        "pk.fields": "order_id,line_item_id",
        "fields.whitelist": "order_id,line_item_id,product_id,unit_price,quantity",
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

- postgres_jdbc_oc_sink_orders_01.json
```
{
    "name": "postgres_jdbc_oc_sink_orders_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:postgresql://localhost:5432/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "connect_dev",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_orders",
        "table.name.format": "orders_sink",
        "pk.fields": "order_id",
        "fields.whitelist": "order_id,order_datetime,customer_id,order_status,store_id",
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

- postgres_jdbc_oc_sink_products_01.json
```
{
    "name": "postgres_jdbc_oc_sink_products_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:postgresql://localhost:5432/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "connect_dev",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "oc_dbo_products",
        "table.name.format": "products_sink",
        "pk.fields": "product_id",
        "fields.whitelist": "product_id,product_name,product_category,unit_price",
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
