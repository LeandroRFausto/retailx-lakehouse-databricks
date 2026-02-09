# RetailX — Teste Técnico de Engenharia de Dados

## 1. Objetivo

Este projeto implementa um pipeline de dados no Databricks seguindo a arquitetura **Lakehouse (Bronze / Silver / Gold)**, com foco em:

- ingestão e tratamento de dados  
- modelagem analítica  
- governança e boas práticas (LGPD, controle de acesso)  
- disponibilização para BI  
- prova de conceito (POC) de agente de IA para consultas em linguagem natural  

O escopo foi mantido **estritamente alinhado ao solicitado no teste**.

---

## 2. Ambiente e Tecnologias

- Databricks (Serverless)  
- Unity Catalog  
- Delta Lake  
- PySpark  
- Power BI  
- OpenAI (via LangChain)  

**Catalog:** `retailx`  
**Schema:** `lakehouse`  

**Storage (Volumes):**
/Volumes/retailx/lakehouse/storage/
landing/
bronze/
silver/
gold/


---

## 3. Organização do Projeto

Todo o pipeline foi implementado em **um único notebook end-to-end**, organizado por seções e subtítulos em Markdown, cobrindo todas as etapas do fluxo de dados.

Essa abordagem foi adotada para:
- facilitar a avaliação do teste  
- evitar instabilidades do ambiente serverless  
- permitir leitura sequencial do raciocínio técnico  

Em um ambiente corporativo, este notebook seria naturalmente **modularizado por camada**.

---

## 4. Versionamento e Estrutura do Repositório (Git)

```text
retailx-lakehouse/
├── docs/
│   └── agente_IA.png
├── notebooks/
│   └── retailx_end_to_end.ipynb
├── powerbi/
│   └── retailx_dashboard.pbix
├── README.md
└── .gitignore

```
O projeto foi versionado em repositório Git privado, com integração nativa do Databricks.

---

## 5. Integração corporativa multi-cloud (Azure e GCP)
Em um ambiente corporativo, é comum que dados operacionais e analíticos estejam distribuídos entre diferentes provedores de nuvem.

A arquitetura proposta considera Azure como origem operacional e GCP como camada de consumo analítico, com o Databricks atuando como núcleo de processamento e governança.

## 5.1 Integração com Azure
### Azure Data Lake Storage Gen2 (ADLS)
Utilizado como camada corporativa de Landing e Bronze.

Funções principais:

- Receber arquivos (CSV, Parquet, JSON)
- Armazenar extrações de bancos relacionais
- Garantir retenção e versionamento
- Servir como ponto único de ingestão

A ingestão no Databricks ocorre via Auto Loader, permitindo:

- leitura incremental
- schema evolution
- processamento resiliente a falhas

### Azure SQL Database
Representa sistemas transacionais (OLTP).

Formas de ingestão:

- CDC / Change Tracking
- Extrações incrementais
- Cargas full apenas para inicialização

Fluxo típico:

1. Extração do Azure SQL
2. Persistência no ADLS (Parquet/Delta)
3. Ingestão no Databricks (Bronze)
4. Transformação para Silver e Gold

### Segurança no Azure:

- Azure Entra ID
- Service Principals / Managed Identities
- ACLs no ADLS
- Private Endpoints

## 5.2 Papel do Databricks na arquitetura
O Databricks atua como núcleo de processamento e orquestração (via Databricks Workflows):

- gatilhos baseados em eventos (File Arrival) para ingestão contínua do Azure.
- dependências de tarefas para carga no GCP.
- processamento distribuído
- padronização Bronze / Silver / Gold
- governança via Unity Catalog
- lineage automático
- aplicação de regras de qualidade

Ele desacopla fontes (Azure) de consumidores (GCP).

## 5.3 Integração com GCP
O GCP atua como camada de consumo analítico.

### Google Cloud Storage (GCS)
Utilizado como camada intermediária para publicação dos dados Gold.

Funções:

- Receber exports em Parquet
- Staging para BigQuery
- Compartilhamento entre projetos

### BigQuery
Utilizado como data warehouse analítico para:

- BI
- exploração ad-hoc
- integração com outros produtos GCP

A lógica pesada permanece no Databricks, evitando complexidade no BI.

### Governança no GCP:

- IAM
- isolamento por projeto/dataset
- (Opcional) Dataplex



## 5.4 Diagrama da arquitetura proposta

```mermaid
---
config:
  look: classic
  layout: fixed
---
flowchart LR
  subgraph Azure["Azure"]
    SQL["Azure SQL Database\n(OLTP)"]
    ADLS["ADLS Gen2\nLanding / Bronze"]
  end

  subgraph DBX["Databricks + Unity Catalog"]
    BR["Bronze (Delta)"]
    SI["Silver (Delta)"]
    GO["Gold (Delta)"]
  end

  subgraph GCP["Google Cloud Platform"]
    GCS["GCS"]
    BQ["BigQuery"]
  end

  SQL --> ADLS
  ADLS --> BR
  BR --> SI
  SI --> GO
  GO --> GCS
  GCS --> BQ
  ```

---

## 6. Camada Bronze — Ingestão

### 6.1 Upload
- Arquivos CSV carregados para a pasta `landing`  
- Dados tratados como **dados brutos (raw)**  

### 6.2 Decisão técnica
O arquivo `customers.csv` foi **descartado propositalmente** pois apresentava duplicidades e inconsistências.

A entidade de clientes foi derivada posteriormente a partir das transações, garantindo maior confiabilidade.

### 6.3 Tabelas Bronze
- `bronze_transactions_raw`  
- `bronze_transaction_items_raw`  
- `bronze_denorm_raw`  

Todas armazenadas em **Delta Lake** e registradas no **Unity Catalog**.

### 6.4 Validação de Qualidade de Dados (Data Quality)
Para garantir a integridade do pipeline antes do consumo, foram implementadas validações automatizadas (`dq_basic`) cobrindo as seguintes dimensões:

- **Volumetria:** Monitoramento da contagem total de registros (`count`) para detecção de anomalias na ingestão.
- **Unicidade (Uniqueness):** Verificação de chaves primárias (`transaction_id`) para garantir zero duplicidades.
- **Completude (Completeness):** Varredura de colunas críticas para quantificar valores nulos (`NULL`).
- **Consistência de Grão:** Validação da cardinalidade após *joins* (ex: tabela desnormalizada) para assegurar que o relacionamento 1:N entre transações e itens não gerou explosão de dados incorreta.

---

## 7. Camada Silver — Limpeza e Normalização

Transformações aplicadas:
- tipagem explícita de colunas  
- normalização de campos textuais  
- deduplicação por chaves de negócio  
- separação entre fatos e dimensões  
- criação de dimensão de datas  

### Tabelas Silver
- `transactions_silver`  
- `transaction_items_silver`  
- `products_silver`  
- `customers_silver` (derivada)  
- `dim_date`  

---

## 8. Camada Gold — Modelo Analítico

### 8.1 Tabela Fato
- **Tabela:** `fact_sales`  
- **Grão:** 1 item por transação  
- **Particionamento:** `year`, `month`  

### 8.2 LGPD e Proteção de Dados
O campo `customer_id` é tratado como dado pessoal sensível.

Na camada Gold, o identificador do cliente é armazenado como:
- **hash irreversível (SHA-256)**  

Essa abordagem permite análises por cliente sem exposição de dados pessoais, seguindo boas práticas de LGPD.

### 8.3 Tabelas Agregadas (Gold)
- `sales_by_region`  
- `sales_by_category`  
- `sales_daily`  
- `sales_by_customer`  

## 8.4 Dicionário de Dados — Camada Gold

Esta seção descreve a semântica das tabelas da camada Gold, incluindo propósito, granularidade e principais campos.  
Ela representa o contrato de dados para consumo analítico e BI.

### Tabela: fact_sales

Descrição:  
Tabela fato central do modelo analítico, representando vendas no nível de item por transação.

Granularidade:  
- 1 linha por item vendido em uma transação

Principais campos:

| Campo           | Tipo       | Descrição |
|-----------------|------------|-----------|
| transaction_id  | STRING     | Identificador único da transação |
| transaction_date| DATE       | Data da transação |
| product_id      | STRING     | Identificador do produto |
| category        | STRING     | Categoria do produto |
| region          | STRING     | Região da venda |
| customer_id     | STRING     | Identificador do cliente (hash SHA-256) |
| quantity        | INT        | Quantidade de itens vendidos |
| total_amount    | DECIMAL    | Valor total da venda do item |
| year            | INT        | Ano da transação (particionamento) |
| month           | INT        | Mês da transação (particionamento) |

Observações:
- O campo `customer_id` é pseudonimizado conforme LGPD.
- Métricas monetárias são aditivas no nível da tabela fato.

---

### Tabela: sales_by_region

Descrição:  
Tabela agregada para análise de vendas por região.

Granularidade:  
- 1 linha por região

Principais campos:

| Campo        | Tipo     | Descrição |
|--------------|----------|-----------|
| region       | STRING   | Região da venda |
| total_sales  | DECIMAL  | Valor total de vendas na região |
| num_orders   | INT      | Número total de transações |
| total_items  | INT      | Quantidade total de itens vendidos |

---

### Tabela: sales_by_category

Descrição:  
Tabela agregada para análise de vendas por categoria de produto.

Granularidade:  
- 1 linha por categoria

Principais campos:

| Campo        | Tipo     | Descrição |
|--------------|----------|-----------|
| category     | STRING   | Categoria do produto |
| total_sales  | DECIMAL  | Valor total de vendas da categoria |
| num_orders   | INT      | Número total de transações |
| total_items  | INT      | Quantidade total de itens vendidos |

---

### Tabela: sales_daily

Descrição:  
Tabela agregada para análise temporal das vendas.

Granularidade:  
- 1 linha por dia

Principais campos:

| Campo           | Tipo     | Descrição |
|-----------------|----------|-----------|
| transaction_date| DATE     | Data da venda |
| total_sales     | DECIMAL  | Valor total de vendas no dia |
| num_orders      | INT      | Número de transações |
| total_items     | INT      | Quantidade de itens vendidos |

---

## 9. Otimização

Foi executado:

```sql
OPTIMIZE retailx.lakehouse.fact_sales
ZORDER BY (region, category, customer_id, product_id);
```

O comportamento observado é esperado e indica que o mecanismo do Delta Lake identificou que o custo de reescrever os dados não traria benefícios de performance, dado o volume minúsculo do seu dataset (apenas 342 KB em 1 arquivo).

"A execução do comando OPTIMIZE ZORDER BY em datasets com volume insignificante (ex: < 10 MB ou arquivo único) resulta em uma operação 'no-op' (sem alterações), conforme design do Delta Lake. O otimizador prioriza evitar Write Amplification quando o custo de reescrita supera o benefício de Data Skipping, visto que a leitura de arquivos únicos pequenos já é otimizada por padrão."

Documentação Oficial (Databricks): 
- "Se você tiver muitos arquivos pequenos... OPTIMIZE compacta-os. Se você não tem arquivos pequenos suficientes [ou apenas um], o OPTIMIZE não é necessário."

Link: Databricks: https://docs.databricks.com/en/delta/optimize.html

---

## 10. Power BI
Fonte de dados
- Conexão direta com Databricks
- Consumo exclusivo da camada Gold

Tabelas utilizadas
- sales_by_region
- sales_by_category
- sales_daily

Visuais
- Vendas por Região — Gráfico de Barras
- Número de vendas - Gráfico de Rosca
- Vendas por Categoria — Barras / Treemap
- Evolução das Vendas — Gráfico de Linha

Filtros
- Região
- Mês
- Categoria

---

## 11. Governança (Unity Catalog)

Demonstração de controle de acesso via GRANT
No ambiente do teste, permissões foram aplicadas no nível de tabela (nível suportado).

## 12. POC de Agente de IA
Foi implementada uma POC de agente de IA utilizando LangChain + OpenAI, permitindo consultas em linguagem natural sobre as tabelas Gold.

### Fluxo
1. Pergunta em linguagem natural
2. Conversão para SQL via LLM
3. Aplicação de guardrails (apenas SELECT, apenas Gold)
4. Execução via spark.sql()
5. Retorno do resultado

Exemplo de consulta:
<p align="center"> <img src="retailx-lakehouse/docs/agente_IA.png" alt="POC" width="900"/> </p>
<br/>

### Segurança
- Credenciais via Databricks Secret Scope
- SQL sanitizado
- Acesso restrito às tabelas Gold

A POC foi executada com sucesso retornando resultados consistentes.


