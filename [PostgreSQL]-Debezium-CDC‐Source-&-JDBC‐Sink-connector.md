# [PostgreSQL]

## <CDC-Source Connector>
### 1. postgresql_cdc_source_oc.json
```
{
    "name": "postgresql_cdc_source_oc",
    "config": {
        "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
        "tasks.max": "1",
        "database.hostname": "localhost",
        "database.port": "5432",
        "database.user": "connect_dev",
        "database.password": "connect_dev",

        "database.dbname": "oc",
        "database.server.name": "pg01",

        "plugin.name": "pgoutput",
        "slot.name": "debezium_01",

        "schema.include_list": "public",
        "table.include.list": "public.customers,public.products,public.orders,public.order_items",
        "database.history.kafka.bootstrap.servers": "localhost:9092",
        "database.history.kafka.topic": "schema-changes.postgresql.oc",

        "database.allowPublicKeyRetrieval": "true",

        "time.precision.mode": "connect",
        "database.connectionTimeZone": "Asia/Seoul",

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


## <JDBC-Sink Connector>
### 1. postgres_jdbc_oc_sink_customers_01.json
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
        "topics": "pg01_public_customers",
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

### 2. postgres_jdbc_oc_sink_orders_01.json
```

    "name": "postgres_jdbc_oc_sink_orders_01",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
        "tasks.max": "1",
        "connection.url": "jdbc:postgresql://localhost:5432/oc_sink",
        "connection.user": "connect_dev",
        "connection.password": "connect_dev",

        "insert.mode": "upsert",
        "delete.enabled":  true,
        "topics": "pg01_public_orders",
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


### 3. postgres_jdbc_oc_sink_order_items_01.json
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
        "topics": "pg01_public_order_items",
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


### 4. postgres_jdbc_oc_sink_products_01.json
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
        "topics": "pg01_public_products",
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
