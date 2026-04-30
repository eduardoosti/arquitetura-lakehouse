FROM postgres:15

RUN cat > /docker-entrypoint-initdb.d/01-init-databases.sh << 'EOF'
#!/bin/bash
set -e

for db in nessie_db airflow_db; do
    echo "Verificando banco: $db"
    EXISTS=$(psql -U "$POSTGRES_USER" -tAc "SELECT 1 FROM pg_database WHERE datname='$db'")
    if [ "$EXISTS" != "1" ]; then
        echo "Criando banco: $db"
        psql -U "$POSTGRES_USER" -c "CREATE DATABASE $db"
    else
        echo "Banco $db já existe."
    fi
done
EOF

RUN chmod +x /docker-entrypoint-initdb.d/01-init-databases.sh
