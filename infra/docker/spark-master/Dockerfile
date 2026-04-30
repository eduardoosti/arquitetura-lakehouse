FROM quay.io/jupyter/pyspark-notebook:spark-3.5.3

USER root

RUN apt-get update && \
    apt-get install -y netcat-traditional curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Create spark work directory and fix permissions completely
RUN mkdir -p /usr/local/spark/work && \
    chown -R 1000:100 /usr/local/spark && \
    chmod -R 777 /usr/local/spark/work

USER jovyan

ENV PYSPARK_PYTHON=/opt/conda/bin/python3 \
    PYSPARK_DRIVER_PYTHON=/opt/conda/bin/python3 \
    SPARK_HOME=/usr/local/spark
