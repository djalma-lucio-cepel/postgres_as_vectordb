# PostgreSQL como Banco de Dados Vetorial

## 📋 Sobre a Apresentação

Este projeto foi desenvolvida com o objetivo de introduzir e demonstrar as capacidades do PostgreSQL como banco de dados vetorial, abordando as capacidades do PostgreSQL como banco de dados vetorial através de suas extensões `pgvector` e `pgai`.

## 🎯 Objetivos

- Compreender os conceitos fundamentais de bancos de dados vetoriais
- Explorar as extensões pgvector e pgai da Timescale para o PostgreSQL
- Demonstrar implementações práticas através de notebooks interativos
- Comparar bancos tradicionais com bancos vetoriais

## 📚 Conteúdo da Apresentação

### 1. Fundamentos Teóricos
- **O que são bancos de dados vetoriais?**
- **Vector Embeddings**: representações numéricas de dados complexos
- **Diferenças entre bancos tradicionais e vetoriais**
- **Pipeline de funcionamento de um banco vetorial**

### 2. Demonstrações Práticas

#### 🔧 Extensão pgvector
- Instalação e configuração da extensão
- Criação de tabelas com colunas vetoriais
- Operações básicas com vetores
- Busca por similaridade

#### 🤖 Extensão pgai
- Integração com modelos de linguagem (LLM)
- Uso do modelo `nomic-embed-text` via Ollama
- Geração automática de embeddings
- Avaliação de similaridade semântica

## 🚀 Como Executar

### Ambiente de Desenvolvimento (Recomendado)

Este projeto utiliza **Dev Containers** para garantir um ambiente de desenvolvimento consistente e isolado. O ambiente inclui:

#### 🐳 Containers Configurados

1. **app** (Ambiente Python)
   - Imagem: `mcr.microsoft.com/devcontainers/python:1-3.13-bookworm`
   - Python 3.13 com todas as dependências instaladas automaticamente
   - Extensões VS Code: Jupyter e Python

2. **db** (TimescaleDB com pgvector/pgai)
   - Imagem: `timescale/timescaledb-ha:pg17`
   - PostgreSQL 17 com extensões vetoriais habilitadas
   - Porta: 5432 (mapeada para o host)

3. **vectorizer-worker** (Processador de Embeddings)
   - Imagem: `timescale/pgai-vectorizer-worker:latest`
   - Worker para processamento automático de vetores
   - Integrado com Ollama para geração de embeddings

4. **ollama** (Servidor de Modelos LLM)
   - Imagem: `ollama/ollama`
   - Servidor local para modelos de linguagem
   - Suporte ao modelo `nomic-embed-text`

#### 📋 Pré-requisitos
- **Docker** e **Docker Compose** instalados
- **Visual Studio Code** com a extensão **Dev Containers**

#### 🔧 Instruções de Execução

1. **Clone o repositório** (se ainda não fez)
2. **Abra o projeto no VS Code**
3. **Execute o comando** `Dev Containers: Reopen in Container`
   - Ou use `Ctrl+Shift+P` → "Dev Containers: Reopen in Container"
4. **Aguarde a construção** do ambiente (primeira execução pode demorar alguns minutos)
5. **As dependências serão instaladas automaticamente** via `uv pip install`

### Execução Manual (Alternativa)

Caso prefira não usar Dev Containers:

```bash
# Certifique-se de ter Python 3.13+ instalado
python --version

# Instale as dependências
pip install -r requirements.txt

# Configure um PostgreSQL com as extensões pgvector e pgai
# (Consulte a documentação oficial para instalação manual)
```

### Executando os Notebooks

1. **Apresentação Principal**: `notebooks/main.ipynb`
   - Conceitos teóricos
   - Visão geral das tecnologias

2. **Demonstração pgvector**: `notebooks/pgvector.ipynb`
   - Implementação básica da extensão pgvector
   - Operações vetoriais fundamentais

3. **Demonstração pgai**: `notebooks/pgai.ipynb`
   - Integração com IA e modelos de linguagem
   - Casos de uso avançados

### Estrutura do Projeto
```
PostgresAsVectorDB/
├── README.md                    # Este arquivo
├── requirements.txt             # Dependências Python
├── .devcontainer/              # Configuração Dev Containers
│   ├── devcontainer.json       # Configuração VS Code
│   └── docker-compose.yml      # Orquestração de containers
├── notebooks/                   # Notebooks da apresentação
│   ├── main.ipynb              # Apresentação principal
│   ├── pgvector.ipynb          # Demo pgvector
│   ├── pgai.ipynb              # Demo pgai
│   └── images/                 # Imagens da apresentação
│       ├── vector_db_and_apps.webp
│       └── vector_db_pipeline.webp
└── src/                        # Código fonte (futuras implementações)
```

## 🏗️ Arquitetura dos Containers

O projeto utiliza uma arquitetura baseada em microserviços com 4 containers principais:

```mermaid
graph TB
    subgraph "Dev Container Environment"
        A[app - Python 3.13] --> B[db - TimescaleDB]
        A --> D[ollama - LLM Server]
        C[vectorizer-worker] --> B
        C --> D
        B --> C
    end
    
    A -.->|Port 5432| HOST[Host Machine]
    D -.->|Port 11434| C
```

### Benefícios da Arquitetura
- **Isolamento**: Cada serviço em seu próprio container
- **Reprodutibilidade**: Ambiente idêntico em qualquer máquina
- **Escalabilidade**: Fácil adição de workers ou réplicas
- **Versionamento**: Controle preciso das versões dos serviços

## 📦 Dependências

### Gerenciamento Automático (Dev Containers)
As dependências são instaladas automaticamente pelo Dev Container usando `uv pip install`:

- **jupyter**: Ambiente de notebooks interativos
- **pgai**: Extensão de IA para PostgreSQL
- **ollama**: Cliente para modelos de linguagem
- **psycopg**: Driver PostgreSQL para Python
- **tqdm**: Barras de progresso

### Serviços de Infraestrutura
- **TimescaleDB**: PostgreSQL 17 com extensões pgvector e pgai
- **Ollama Server**: Servidor local de modelos LLM
- **Vectorizer Worker**: Processamento automático de embeddings

## 🔑 Conceitos Chave Abordados

### Bancos de Dados Tradicionais vs. Vetoriais

| Tradicionais | Vetoriais |
|--------------|-----------|
| Dados escalares (texto, números) | Vetores multidimensionais |
| Correspondência exata | Métrica de similaridade |
| Linhas e colunas | Algoritmos ANN (Approximate Nearest Neighbor) |
| Consultas determinísticas | Busca por proximidade |

### Pipeline de Banco Vetorial

1. **Indexação**: Vetores são indexados usando algoritmos como PQ, LSH ou HNSW
2. **Consulta**: Comparação com vetores do dataset usando métricas de similaridade
3. **Pós-processamento**: Re-ranqueamento e refinamento dos resultados

## 🔗 Recursos e Referências

- [pgvector - Extensão de vetores para PostgreSQL](https://github.com/pgvector/pgvector)
- [pgai - IA generativa para PostgreSQL](https://github.com/timescale/pgai)
- [Documentação Ollama Python](https://github.com/ollama/ollama-python)
- [What is a Vector Database - Pinecone](https://www.pinecone.io/learn/vector-database/)
- [Psycopg 3 Documentation](https://www.psycopg.org/psycopg3/docs/)

## 👥 Público-Alvo

Esta apresentação é direcionada para:
- Desenvolvedores interessados em bancos vetoriais
- Profissionais de dados e machine learning

## 🔄 Próximos Passos

Após a apresentação, explore:
1. Implementações práticas com dados reais
2. Otimização de performance em cenários de produção
3. Integração com frameworks de IA existentes
4. Desenvolvimento de aplicações RAG (Retrieval Augmented Generation)
