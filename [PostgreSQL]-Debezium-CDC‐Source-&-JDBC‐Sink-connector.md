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
        "database.connectionTimeZone": "UTC",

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


### 1. postgresql_cdc_source_oc_all_tables.json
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
        "database.server.name": "pg02",

        "plugin.name": "pgoutput",
        "slot.name": "debezium_01",
        "publication.name": "pub_filtered",
        "publication.autocreate.mode": "all_tables", 

        "schema.include_list": "public",
        "table.include.list": "public.customerspublic.orders",
        "database.history.kafka.bootstrap.servers": "localhost:9092",
        "database.history.kafka.topic": "schema-changes.postgresql.oc",

        "database.allowPublicKeyRetrieval": "true",

        "time.precision.mode": "connect",
        "database.connectionTimeZone": "UTC",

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


drwxrwxr-x  2 anakin anakin 4096  1월  8 09:41 pg01_public_customers-0/
drwxrwxr-x  2 anakin anakin 4096  1월  8 09:41 pg01_public_order_items-
drwxrwxr-x  2 anakin anakin 4096  1월  8 09:41 pg01_public_orders-0/
drwxrwxr-x  2 anakin anakin 4096  1월  8 09:41 pg01_public_products-0/







## <JDBC-Sink Connector>
### 1. postgres_jdbc_oc_sink_customers_01.json
```
{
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

        "db.timezone": "UTC",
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


### 2. postgres_jdbc_oc_sink_order_items_01.json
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

        "db.timezone": "UTC",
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



### 3. postgres_jdbc_oc_sink_orders_01.json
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
        "topics": "pg01_public_orders",
        "table.name.format": "orders_sink",
        "pk.fields": "order_id",
        "fields.whitelist": "order_id,order_datetime,customer_id,order_status,store_id",
        "pk.mode": "record_key",
        "auto.create": false,
        "auto.evolve": false,
        "max.retries": 3,

        "db.timezone": "UTC",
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

        "db.timezone": "UTC",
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

## <DDL for PostgreSQL>

### 1. CREATE TABLE for oc
```
\connect oc;

DROP TABLE public.customers ;
DROP TABLE public.products ;
DROP TABLE public.orders ;
DROP TABLE public.order_items ;


CREATE TABLE public.customers (
	customer_id int NOT NULL,
	email_address varchar(255) NOT NULL,
	full_name varchar(255) NOT NULL,
	primary key (customer_id)
);

CREATE TABLE public.products (
	product_id int NOT NULL ,
	product_name varchar(100) NULL,
	product_category varchar(200) NULL,
	unit_price numeric(10, 2) null,
	primary key (product_id)
);

CREATE TABLE public.orders (
	order_id int NOT NULL,
	order_datetime timestamp NOT NULL,
	customer_id int NOT NULL,
	order_status varchar(10) NOT NULL,
	store_id int NOT NULL,
	primary key (order_id)
) ;

CREATE TABLE public.order_items (
	order_id int NOT NULL,
	line_item_id int NOT NULL,
	product_id int NOT NULL,
	unit_price numeric(10, 2) NOT NULL,
	quantity int NOT NULL,
	primary key (order_id, line_item_id)
);


insert into customers values (1, 'testaddress_01@testdomain', 'testuser_01');
insert into customers values (2, 'testaddress_02@testdomain', 'testuser_02');
insert into customers values (3, 'testaddress_03@testdomain', 'testuser_03');
insert into customers values (4, 'testaddress_04@testdomain', 'testuser_04');
insert into customers values (5, 'testaddress_05@testdomain', 'testuser_05');

insert into orders values(1, now(), 1, 'delivered', 1);
insert into orders values(2, now(), 2, 'delivered', 2);
insert into orders values(3, now(), 3, 'delivered', 3);
insert into orders values(4, now(), 4, 'delivered', 4);
insert into orders values(5, now(), 5, 'delivered', 5);

insert into products values(1, 'testproduct1', 'testcategory1', 100);
insert into products values(2, 'testproduct2', 'testcategory2', 200);
insert into products values(3, 'testproduct3', 'testcategory3', 300);
insert into products values(4, 'testproduct4', 'testcategory4', 400);
insert into products values(5, 'testproduct5', 'testcategory5', 500);

insert into order_items values(1, 1, 1, 100, 1);
insert into order_items values(2, 2, 2, 200, 2);
insert into order_items values(3, 3, 3, 300, 3);
insert into order_items values(4, 4, 4, 400, 4);
insert into order_items values(5, 5, 5, 500, 5);


select * from customers;
select * from products;
select * from orders;
select * from order_items;
```


### 2. CREATE TABLE for oc_sink
```
\connect oc_sink;

DROP TABLE public.customers_sink ;
DROP TABLE public.products_sink ;
DROP TABLE public.orders_sink ;
DROP TABLE public.order_items_sink ;


CREATE TABLE public.customers_sink (
	customer_id int NOT NULL PRIMARY KEY,
	email_address varchar(255) NOT NULL,
	full_name varchar(255) NOT null,
	cre_dtm date default CURRENT_DATE
);

CREATE TABLE public.products_sink (
	product_id int NOT NULL PRIMARY KEY,
	product_name varchar(100) NULL,
	product_category varchar(200) NULL,
	unit_price numeric null,
	cre_dtm date default CURRENT_DATE
);

CREATE TABLE public.orders_sink (
	order_id int NOT NULL PRIMARY KEY,
	order_datetime timestamp NOT NULL,
	customer_id int NOT NULL,
	order_status varchar(10) NOT NULL,
	store_id int NOT null,
	cre_dtm date default CURRENT_DATE
) ;

CREATE TABLE public.order_items_sink (
	order_id int NOT NULL,
	line_item_id int NOT NULL,
	product_id int NOT NULL,
	unit_price numeric(10, 2) NOT NULL,
	quantity int NOT NULL,
	cre_dtm date default CURRENT_DATE,
	primary key (order_id, line_item_id)
);


select 'postgresql-customers_sink;  ' as tname, count(*) as cnt from customers_sink UNION ALL
select 'postgresql-products_sink;   ' as tname, count(*) as cnt from products_sink UNION ALL
select 'postgresql-orders_sink;     ' as tname, count(*) as cnt from orders_sink UNION ALL
select 'postgresql-order_items_sink;' as tname, count(*) as cnt from order_items_sink;

select * from customers_sink;
select * from products_sink;
select * from orders_sink;
select * from order_items_sink;
```


