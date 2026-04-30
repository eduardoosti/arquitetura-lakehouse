FROM apache/airflow:3.0.2

USER root
RUN apt-get update && \
    apt-get install -y default-jre default-jre-headless iputils-ping && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Define JAVA_HOME para o default-java instalado
ENV JAVA_HOME=/usr/lib/jvm/default-java
ENV PATH="$JAVA_HOME/bin:$PATH"

USER airflow
RUN pip install --no-cache-dir airflow-code-editor pyspark==3.5.3
