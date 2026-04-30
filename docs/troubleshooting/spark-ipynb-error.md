# Erro do spark.ipynb

## Sintoma original

O notebook falhava com erro de serializacao/deserializacao do Spark ao executar `df.show()`:

- `Py4JJavaError`
- `java.io.InvalidClassException: org.apache.spark.scheduler.Task`
- incompatibilidade entre driver e executores

## Causa raiz

O ambiente estava misturando imagens diferentes para Spark/Jupyter e para os workers, o que gerava incompatibilidade de runtime e de classes internas do Spark.

## Correcao aplicada

- Padronizacao dos containers Spark para a mesma base de imagem
- Ajuste de `PYSPARK_PYTHON` e `PYSPARK_DRIVER_PYTHON`
- Correcao de permissao no diretorio de trabalho do Spark

## Resultado esperado

O `spark.ipynb` deve conseguir criar `SparkSession`, gerar DataFrame e executar `df.show()` sem erro de versao ou serializacao.
