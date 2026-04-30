# Endereços e Configurações Úteis

## Interfaces Web

- **HDFS UI**: http://localhost:9870
- **Spark UI**: http://localhost:8082
- **Jupyter**: http://localhost:8888
- **Nessie**: http://localhost:19120
- **Trino**: http://localhost:8081
- **Airflow**: http://localhost:8080 (Usuário: `airflow` | Senha: `airflow`)

## Internos

- **Warehouse base**: `hdfs://namenode:9000`

## Declaração Recomendada para o Spark (Jupyter)

```python
spark = SparkSession.builder \
    .master("spark://spark-master:7077") \
    .appName("JupyterTest") \
    .config("spark.sql.extensions", "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions") \
    .config("spark.sql.catalog.nessie", "org.apache.iceberg.spark.SparkCatalog") \
    .config("spark.sql.catalog.nessie.catalog-impl", "org.apache.iceberg.nessie.NessieCatalog") \
    .config("spark.sql.catalog.nessie.uri", "http://nessie:19120/api/v2") \
    .config("spark.sql.catalog.nessie.ref", "main") \
    .config("spark.sql.catalog.nessie.warehouse", "hdfs://namenode:9000/dados") \
    .config("spark.sql.defaultCatalog", "nessie") \
    .config("spark.jars.packages", "org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.9.1,org.projectnessie.nessie-integrations:nessie-spark-extensions-3.5_2.12:0.104.1") \
    .getOrCreate()
```