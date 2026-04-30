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
- [Contribuindo](#contribuindo)
- [Licença](#licença)

## 🎯 Visão Geral

Este projeto implementa uma arquitetura Lakehouse que oferece:

- **Data Lake**: Armazenamento centralizado de dados brutos em múltiplos formatos
- **Data Warehouse**: Estrutura de dados otimizada para análise e consultas
- **Processamento ETL**: Pipeline automatizado de extração, transformação e carregamento
- **Governança de Dados**: Controle de acesso, qualidade e lineagem dos dados
- **Escalabilidade**: Ambiente containerizado pronto para produção

### Benefícios

✅ Flexibilidade dos Data Lakes + Confiabilidade dos Data Warehouses  
✅ Ambiente reproduzível com Docker  
✅ Fácil escalabilidade e manutenção  
✅ Separação clara de responsabilidades  
✅ Suporte a múltiplos formatos de dados  

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│                    Camada de Ingestão                    │
│              (Dados Brutos / Fontes Externas)           │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                   Data Lake (Bronze)                     │
│           (Dados Brutos - Múltiplos Formatos)           │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              Processamento ETL / ELT                     │
│        (Transformação, Limpeza, Validação)              │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
┌───────▼──────────┐   ┌─────────▼──────────┐
│  Silver Layer    │   │   Staging Area     │
│ (Dados Limpos)   │   │  (Dados Temporários)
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
│        (BI Tools, Dashboards, Aplicações)               │
└─────────────────────────────────────────────────────────┘
```

## 📦 Pré-requisitos

- **Docker**: Versão 20.10 ou superior
- **Docker Compose**: Versão 1.29 ou superior
- **Git**: Para clonar o repositório
- **Espaço em disco**: Mínimo 20GB recomendado
- **Memória RAM**: Mínimo 8GB recomendado

### Verificar instalação

```bash
docker --version
docker-compose --version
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
docker-compose up -d
```

### 4. Verificar status dos containers

```bash
docker-compose ps
```

Todos os serviços devem estar com status `Up`.

## ⚙️ Configuração

### Variáveis de Ambiente

Edite o arquivo `.env` para configurar:

```env
# Banco de Dados
POSTGRES_USER=lakehouse_user
POSTGRES_PASSWORD=senha_segura_aqui
POSTGRES_DB=lakehouse

# Apache Airflow
AIRFLOW_UID=50000
AIRFLOW_GID=0

# Spark
SPARK_DRIVER_MEMORY=2g
SPARK_EXECUTOR_MEMORY=2g

# Data Lake
DATA_LAKE_PATH=/data/lake
```

### Inicializar Banco de Dados

```bash
docker-compose exec postgres psql -U lakehouse_user -d lakehouse < scripts/init_db.sql
```

## 📖 Como Usar

### Subir o Ambiente

```bash
docker-compose up -d
```

### Acessar os Serviços

| Serviço | URL | Credenciais |
|---------|-----|-------------|
| Apache Airflow | http://localhost:8080 | admin / admin |
| PostgreSQL | localhost:5432 | lakehouse_user / senha |
| Jupyter Notebook | http://localhost:8888 | Token no console |
| Spark Master | http://localhost:8081 | - |
| MinIO (S3) | http://localhost:9000 | minioadmin / minioadmin |

### Executar um Pipeline ETL

```bash
# Via Airflow UI (recomendado)
# Acesse http://localhost:8080 e ative um DAG

# Via linha de comando
docker-compose exec airflow airflow dags test seu_dag
```

### Carregar Dados no Data Lake

```bash
# Copiar arquivo para o container
docker-compose cp seu_arquivo.csv data_lake:/data/lake/bronze/

# Ou usar S3/MinIO
aws s3 cp seu_arquivo.csv s3://lakehouse/bronze/
```

### Consultar Dados

```bash
# Via SQL (PostgreSQL)
docker-compose exec postgres psql -U lakehouse_user -d lakehouse \
  -c "SELECT * FROM gold.sua_tabela LIMIT 10;"

# Via PySpark (Jupyter)
# Acesse Jupyter e use spark.sql("SELECT ...")
```

### Parar o Ambiente

```bash
docker-compose down
```

### Limpar Volume de Dados

```bash
docker-compose down -v
```

## 📂 Estrutura do Projeto

```
arquitetura-lakehouse/
├── docker-compose.yml          # Configuração dos containers
├── .env.example                # Variáveis de ambiente modelo
├── .dockerignore               # Arquivos ignorados no build
├── Dockerfile                  # Imagem customizada
├── scripts/                    # Scripts SQL e utilitários
│   ├── init_db.sql            # Inicialização do banco
│   ├── create_tables.sql      # Criação de tabelas
│   └── sample_data.sql        # Dados de exemplo
├── dags/                       # DAGs do Apache Airflow
│   ├── bronze_ingestion.py    # Pipeline de ingestão
│   ├── silver_processing.py   # Processamento Silver
│   └── gold_transformation.py # Transformação Gold
├── notebooks/                  # Jupyter Notebooks
│   ├── exploratory_analysis.ipynb
│   └── data_validation.ipynb
├── data/                       # Volumes montados
│   ├── lake/                  # Data Lake
│   ├── warehouse/             # Data Warehouse
│   └── raw/                   # Dados brutos
├── config/                     # Arquivos de configuração
│   ├── spark-defaults.conf
│   └── airflow.cfg
├── docs/                       # Documentação adicional
│   ├── ARCHITECTURE.md        # Detalhes arquitetura
│   ├── ETL_PIPELINES.md       # Documentação ETL
│   └── TROUBLESHOOTING.md     # Resolução de problemas
├── tests/                      # Testes
│   ├── test_etl.py
│   └── test_transformations.py
└── README.md                   # Este arquivo
```

## 🔧 Componentes

### Apache Airflow
Orquestrador de workflows para agendamento e monitoramento de pipelines ETL.

- **Porta**: 8080
- **Função**: Coordenação e agendamento de DAGs

### PostgreSQL
Banco de dados relacional para armazenar metadados e dados estruturados.

- **Porta**: 5432
- **Função**: Data Warehouse (Gold Layer)

### Apache Spark
Engine de processamento distribuído para transformações em escala.

- **Master**: localhost:8081
- **Função**: Processamento ETL paralelo

### MinIO (S3 compatível)
Armazenamento de objetos compatível com S3 para Data Lake.

- **Porta**: 9000
- **Função**: Armazenamento de dados brutos (Bronze Layer)

### Jupyter Notebook
Ambiente interativo para análise exploratória e desenvolvimento.

- **Porta**: 8888
- **Função**: Análise e prototipagem

## 🐛 Troubleshooting

### Container não inicia

```bash
# Ver logs
docker-compose logs -f nome_servico

# Reiniciar
docker-compose restart nome_servico
```

### Erro de conexão ao banco de dados

```bash
# Verificar conectividade
docker-compose exec postgres pg_isready
```

### Sem espaço em disco

```bash
# Limpar images e volumes não utilizados
docker system prune -a --volumes
```

Para mais soluções, veja [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)

## 📚 Documentação Adicional

- [Arquitetura Detalhada](docs/ARCHITECTURE.md)
- [Pipelines ETL](docs/ETL_PIPELINES.md)
- [Guia de Desenvolvimento](docs/DEVELOPMENT.md)
- [Best Practices](docs/BEST_PRACTICES.md)

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### Padrões de Código

- Utilize type hints em Python
- Siga PEP 8
- Adicione testes para novas funcionalidades
- Documente mudanças significativas

## 📄 Licença

Este projeto está sob a licença MIT. Veja [LICENSE](LICENSE) para detalhes.

## ✉️ Contato

- **Autor**: Eduardo Osti
- **Email**: [seu-email@example.com]
- **GitHub**: [@eduardoosti](https://github.com/eduardoosti)

---

**Última atualização**: 30/04/2026

Desenvolvido com ❤️ para comunidade de dados
