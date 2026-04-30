# 🏛️ Arquitetura Lakehouse em Docker

Uma implementação completa de uma arquitetura moderna **Lakehouse** containerizada com Docker, combinando os melhores aspectos de Data Warehouses e Data Lakes.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Como Usar](#como-usar)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Componentes](#componentes)

## 🎯 Visão Geral

Este projeto implementa uma arquitetura Lakehouse que oferece:

- **Data Lake**: Armazenamento centralizado de dados brutos via HDFS
- **Catálogo Iceberg/Nessie**: Controle transacional e versionamento de tabelas
- **Processamento ETL**: Pipeline automatizado com Apache Spark
- **Orquestração**: Agendamento e monitoramento de pipelines com Apache Airflow
- **Query Engine**: Consultas SQL federadas com Trino
- **Escalabilidade**: Ambiente containerizado pronto para desenvolvimento e estudo

### Benefícios

✅ Flexibilidade dos Data Lakes + Confiabilidade dos Data Warehouses  
✅ Ambiente reproduzível com Docker  
✅ Fácil escalabilidade e manutenção  
✅ Separação clara de responsabilidades  
✅ Suporte ao formato Apache Iceberg com versionamento via Nessie  

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│                    Camada de Ingestão                    │
│              (Dados Brutos / Fontes Externas)           │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                   Data Lake (Bronze)                     │
│           (HDFS — Múltiplos Formatos / Iceberg)         │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              Processamento ETL / ELT                     │
│        (Apache Spark — Transformação, Limpeza)          │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
┌───────▼──────────┐   ┌─────────▼──────────┐
│  Silver Layer    │   │   Staging Area     │
│ (Dados Limpos)   │   │  (Dados Temporários)│
└───────┬──────────┘   └─────────┬──────────┘
        │                         │
        └────────────┬────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              Gold Layer / Data Warehouse                 │
│         (Dados Otimizados para Análise)                 │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              Camada de Apresentação                      │
│        (Trino, Jupyter, BI Tools, Dashboards)           │
└─────────────────────────────────────────────────────────┘
```

## 📦 Pré-requisitos

- **Docker**: Versão 24.0 ou superior
- **Docker Compose**: Plugin v2 (incluso no Docker Desktop)
- **Git**: Para clonar o repositório
- **Espaço em disco**: Mínimo 20GB recomendado
- **Memória RAM**: Mínimo 8GB recomendado

### Verificar instalação

```bash
docker --version
docker compose version
```

## 🚀 Instalação

### 1. Clonar o repositório

```bash
git clone https://github.com/eduardoosti/arquitetura-lakehouse.git
cd arquitetura-lakehouse
```

### 2. Configurar variáveis de ambiente

```bash
cp .env.example .env
# Edite o arquivo .env com suas configurações
```

### 3. Iniciar os serviços

```bash
docker compose up -d
```

### 4. Verificar status dos containers

```bash
docker compose ps
```

Todos os serviços devem estar com status `Up` ou `healthy`.

## ⚙️ Configuração

### Variáveis de Ambiente

Edite o arquivo `.env` (criado a partir de `.env.example`) para configurar:

```env
# PostgreSQL (usado pelo Airflow e Nessie)
POSTGRES_PASSWORD=senha_segura_aqui

# Apache Airflow
AIRFLOW_UID=50000
AIRFLOW__CORE__FERNET_KEY=<chave gerada com python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())">
AIRFLOW__API_AUTH__JWT_SECRET=<string aleatória segura>
_AIRFLOW_WWW_USER_USERNAME=airflow
_AIRFLOW_WWW_USER_PASSWORD=senha_segura_aqui
```

## 📖 Como Usar

### Subir o Ambiente

```bash
docker compose up -d
```

### Acessar os Serviços

| Serviço | URL | Credenciais |
|---------|-----|-------------|
| Apache Airflow | http://localhost:8080 | airflow / airflow (padrão) |
| Spark Master UI | http://localhost:8082 | - |
| Jupyter Notebook | http://localhost:8888 | sem token |
| Trino | http://localhost:8081 | - |
| Nessie API | http://localhost:19120 | - |
| HDFS NameNode UI | http://localhost:9870 | - |
| PostgreSQL | localhost:5432 | postgres / (POSTGRES_PASSWORD) |

### Executar um Pipeline ETL

```bash
# Via Airflow UI (recomendado)
# Acesse http://localhost:8080 e ative um DAG

# Via linha de comando
docker compose exec airflow-scheduler airflow dags test seu_dag
```

### Consultar Dados via Trino

```bash
docker compose exec trino trino --execute "SELECT * FROM nessie.gestao_pessoas.funcionarios LIMIT 10;"
```

### Usar o Jupyter com Spark + Iceberg + Nessie

Acesse http://localhost:8888 e abra o notebook `spark.ipynb`. A `SparkSession` recomendada é:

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
    .config("spark.jars.packages", "org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.10.0,org.projectnessie.nessie-integrations:nessie-spark-extensions-3.5_2.12:0.104.1") \
    .getOrCreate()
```

### Parar o Ambiente

```bash
docker compose down
```

### Limpar Volumes de Dados

```bash
docker compose down -v
```

## 📂 Estrutura do Projeto

```
arquitetura-lakehouse/
├── docker-compose.yaml         # Configuração dos containers e orquestração
├── .env.example                # Variáveis de ambiente modelo
├── .gitignore                  # Arquivos ignorados pelo Git
├── airflow/                    # Diretório montado no Airflow
│   ├── config/                # Arquivos de configuração do Airflow
│   ├── dags/                  # DAGs do Apache Airflow
│   ├── logs/                  # Logs (gerado em runtime)
│   └── plugins/               # Plugins customizados
├── docs/                       # Documentação adicional do projeto
│   ├── endpoints.md
│   └── troubleshooting/
├── infra/                      # Configuração de Infraestrutura e Imagens Customizadas
│   └── docker/
│       ├── airflow/           # Dockerfile customizado do Airflow (com Java e PySpark)
│       ├── postgres/          # Dockerfile e scripts de inicialização do PostgreSQL
│       └── spark-master/      # Dockerfile customizado do Spark (utilizado no master e workers)
├── notebooks/                  # Jupyter Notebooks
│   ├── spark-warehouse/       # Diretório local utilizado pelo Spark local mode
│   └── spark.ipynb            # Exemplo interativo Spark + Iceberg + Nessie
├── trino/                      # Configurações do Trino Engine
│   ├── trino-config/
│   │   ├── config.properties
│   │   ├── jvm.config
│   │   ├── node.properties
│   │   └── catalog/
│   │       └── nessie.properties  # Catálogo Iceberg apontando pro Nessie
│   └── trino-dados/           # Diretório local para dados temporários do Trino
└── README.md                   # Este arquivo
```

## 🔧 Componentes

### Apache Airflow
Orquestrador de workflows para agendamento e monitoramento de pipelines ETL.

- **Porta**: 8080
- **Função**: Coordenação e agendamento de DAGs

### PostgreSQL
Banco de dados relacional compartilhado pelo Airflow (metadados) e Nessie (store).

- **Porta**: 5432
- **Bancos**: `airflow_db`, `nessie_db`

### Apache Spark
Engine de processamento distribuído para transformações em escala.

- **Master UI**: http://localhost:8082
- **Porta Spark**: 7077
- **Função**: Processamento ETL paralelo com suporte a Iceberg

### Project Nessie
Catálogo de dados com controle de versão (estilo Git) para tabelas Iceberg.

- **Porta**: 19120
- **API**: `http://nessie:19120/api/v2`
- **Função**: Versionamento e governança de tabelas Iceberg

### Trino
Query engine SQL distribuído para consultas sobre o Data Lake.

- **Porta**: 8081
- **Função**: Consultas SQL federadas sobre tabelas Iceberg/Nessie

### HDFS (Hadoop)
Sistema de arquivos distribuído para armazenamento do Data Lake.

- **NameNode UI**: http://localhost:9870
- **Endereço interno**: `hdfs://namenode:9000`
- **Função**: Armazenamento físico dos dados (warehouse Iceberg)

### Jupyter Notebook
Ambiente interativo para análise exploratória e desenvolvimento.

- **Porta**: 8888
- **Função**: Análise e prototipagem com PySpark

### Redis
Broker de mensagens para o Celery Executor do Airflow.

- **Função**: Fila de tarefas para workers do Airflow

## 🐛 Troubleshooting

### Container não inicia

```bash
# Ver logs
docker compose logs -f nome_servico

# Reiniciar
docker compose restart nome_servico
```

### Erro de conexão ao banco de dados

```bash
# Verificar conectividade
docker compose exec postgres pg_isready -U postgres
```

### Sem espaço em disco

```bash
# Limpar images e volumes não utilizados
docker system prune -a --volumes
```

### Erro ao conectar Spark ao Nessie

Verifique se o Nessie está saudável antes de iniciar uma SparkSession:

```bash
curl http://localhost:19120/api/v2/config
```

---

**Última atualização**: 30/04/2026

Desenvolvido com ❤️ para comunidade de dados
