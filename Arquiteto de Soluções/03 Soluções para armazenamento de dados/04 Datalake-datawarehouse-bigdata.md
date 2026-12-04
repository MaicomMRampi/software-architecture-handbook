# 🌊 Big Data, Data Warehouse e Data Lake

> Três termos que vivem juntos e são confundidos o tempo todo. Um é o **problema**, os outros dois são **soluções** diferentes para guardar dados. Aqui fica claro quem é quem.

**Trilha 3 e 4: Bancos de Dados, Armazenamento e Cloud** · Referência: *Database System Concepts* (Silberschatz) + *Designing Data-Intensive Applications* (Kleppmann)

---

## 📌 Sumário

- [A confusão (e como desfazer)](#-a-confusão-e-como-desfazer)
- [Big Data: o problema](#-big-data-o-problema)
- [Data Warehouse: o armazém organizado](#-data-warehouse-o-armazém-organizado)
- [Data Lake: o reservatório bruto](#-data-lake-o-reservatório-bruto)
- [Data Lakehouse: a fusão](#-data-lakehouse-a-fusão)
- [A grande tabela comparativa](#-a-grande-tabela-comparativa)
- [Schema-on-write x schema-on-read](#-o-conceito-que-separa-tudo-schema-on-write-x-schema-on-read)
- [ETL x ELT](#-etl-x-elt)
- [Como eles trabalham juntos](#-como-eles-trabalham-juntos-na-vida-real)
- [Na nuvem](#-na-nuvem-os-serviços)
- [Leituras](#-leituras)

---

## 🧭 A confusão (e como desfazer)

Antes de qualquer definição, entenda a diferença de **natureza** dos três termos:

```
BIG DATA          →  é o PROBLEMA   (dados grandes demais para o tradicional)
DATA WAREHOUSE    →  é uma SOLUÇÃO  (guardar dados já organizados para análise)
DATA LAKE         →  é uma SOLUÇÃO  (guardar dados brutos de qualquer tipo)
```

Confundir os três é como confundir "trânsito" (o problema) com "metrô" e "ônibus" (duas soluções). Big Data é o trânsito; Warehouse e Lake são dois jeitos de transportar.

---

## 📈 Big Data: o problema

**O que é:** o termo para dados tão **grandes, rápidos e variados** que as ferramentas tradicionais (um PostgreSQL numa máquina) não dão conta. Não é uma tecnologia, é uma **situação**.

**Analogia:** não é um "tipo de caminhão", é a **enchente** que você precisa conter. Big Data é o cenário; warehouse e lake são as represas.

**Os 5 V's** (a definição clássica, cai em prova):

| V | Significa | Exemplo |
|---|---|---|
| **Volume** | Quantidade massiva (terabytes, petabytes) | Todos os cliques de um e-commerce por ano |
| **Velocidade** | Dados chegando muito rápido | Eventos de milhões de dispositivos IoT por segundo |
| **Variedade** | Formatos diferentes | Texto, vídeo, log, JSON, imagem, planilha |
| **Veracidade** | Qualidade/confiabilidade incerta | Dados sujos, duplicados, incompletos |
| **Valor** | O que de útil dá para extrair | O insight que justifica guardar tudo |

**Ferramentas associadas:** Hadoop, Spark, Kafka. São tecnologias feitas para **processar** Big Data, distribuindo o trabalho por muitas máquinas.

> **Ponto-chave:** quando alguém diz "temos um problema de Big Data", está dizendo "nossos dados estouraram o que um banco normal aguenta". A resposta a esse problema é **onde** guardar (warehouse ou lake) e **como** processar (Spark etc.).

---

## 🏛️ Data Warehouse: o armazém organizado

**O que é:** um repositório central de dados **já tratados, estruturados e organizados** especificamente para **análise e BI**. Os dados entram **limpos e no formato certo**. É o lar do OLAP.

**Analogia:** uma **biblioteca**. Todo livro chega catalogado, etiquetado e colocado na prateleira certa. Você acha o que quer rapidíssimo, mas **dá trabalho catalogar** cada livro na entrada, e só entram livros (não entram DVDs, nem fotos soltas).

**Características:**
- Dados **estruturados** (tabelas), prontos para consulta.
- **Schema-on-write:** a estrutura é definida **na entrada**. O dado é transformado antes de ser guardado.
- Otimizado para **consultas analíticas rápidas** (relatórios, dashboards, BI).
- Dados **confiáveis e consistentes** (já foram limpos).
- Mais **caro** por armazenamento, porque é otimizado para performance.

**Quem usa:** analistas de negócio, diretoria, ferramentas de BI (Power BI, Looker).

**Exemplo real:** a diretoria consultando "faturamento por região nos últimos 5 anos". Os dados já estão limpos e modelados em cubos (fato e dimensão), então a resposta vem em segundos.

**Ferramentas:** Amazon Redshift, Google BigQuery, Snowflake, Azure Synapse.

---

## 🌊 Data Lake: o reservatório bruto

**O que é:** um repositório gigante que guarda dados **brutos, em qualquer formato**, do jeito que chegaram, **sem tratar na entrada**. Estruturados, semiestruturados e não estruturados, tudo junto.

**Analogia:** um **lago** (daí o nome). Todo rio despeja nele: água limpa, barro, folhas, peixes. Você joga tudo dentro **sem filtrar**, e **filtra depois**, na hora de usar. Barato de encher, mas, se ninguém organizar, vira um **"pântano de dados"** (data swamp): cheio de coisa que ninguém sabe o que é.

**Características:**
- Guarda **qualquer tipo**: JSON, CSV, vídeo, log, imagem, Parquet.
- **Schema-on-read:** a estrutura só é aplicada **na hora de ler**. Você joga o dado cru e decide o formato depois.
- **Barato:** fica sobre **object storage** (S3, Blob, GCS).
- Flexível: ideal para ciência de dados e Machine Learning, que precisam do dado cru.
- **Risco:** sem governança, vira um depósito bagunçado onde ninguém acha nada.

**Quem usa:** cientistas de dados, engenheiros de ML, que querem o dado original sem perder nada na limpeza.

**Exemplo real:** uma empresa jogando no S3 **todos** os logs, cliques, vídeos e sensores brutos, para só depois um time decidir o que analisar e como.

**Ferramentas:** Amazon S3 + AWS Lake Formation, Azure Data Lake Storage, Google Cloud Storage.

---

## 🏠 Data Lakehouse: a fusão

**O que é:** a geração mais nova, que junta a **flexibilidade e baixo custo do Data Lake** com a **organização e performance do Data Warehouse**. A ideia: guardar dado bruto e barato, mas com estrutura e governança por cima, num só lugar.

**Analogia:** um **lago com um bibliotecário morando ao lado**. Você ainda despeja tudo (barato e flexível), mas há catálogo e organização para achar e confiar no que precisa.

**Por que surgiu:** manter um lake **e** um warehouse separados é caro e gera cópias duplicadas. O lakehouse tenta resolver os dois problemas num lugar só.

**Ferramentas:** Databricks (Delta Lake), Apache Iceberg, Snowflake (recursos de lakehouse).

---

## 📊 A grande tabela comparativa

| Característica | Data Warehouse | Data Lake |
|---|---|---|
| **Tipo de dado** | Estruturado, já tratado | Qualquer tipo, bruto |
| **Schema** | Na escrita (schema-on-write) | Na leitura (schema-on-read) |
| **Quando trata o dado** | Antes de guardar | Na hora de usar |
| **Custo de armazenamento** | Mais alto | Baixo (object storage) |
| **Performance de consulta** | Alta (otimizado) | Varia (precisa processar) |
| **Usuário típico** | Analista de negócio, BI | Cientista de dados, ML |
| **Flexibilidade** | Baixa (formato fixo) | Alta (aceita tudo) |
| **Risco** | Rígido, caro para mudar | Virar "pântano de dados" |
| **Analogia** | Biblioteca catalogada | Lago onde tudo é despejado |
| **Exemplos** | Redshift, BigQuery, Snowflake | S3 + Lake Formation, ADLS |

---

## 🔑 O conceito que separa tudo: schema-on-write x schema-on-read

Esta é a diferença **mais importante** entre warehouse e lake, e a que mais cai:

- **Schema-on-write (Warehouse):** você define a estrutura **antes** de gravar. O dado é limpo e moldado na entrada. Garante qualidade, mas é rígido e dá trabalho na entrada.
  - *Analogia:* a biblioteca que **só aceita** o livro depois de catalogado.

- **Schema-on-read (Lake):** você grava o dado **como veio** e só dá estrutura **quando vai ler**. Flexível e rápido de encher, mas a qualidade fica por sua conta na leitura.
  - *Analogia:* o lago que **aceita tudo**, e você filtra quando for pescar.

É o mesmo contraste entre **relacional (schema-on-write)** e **NoSQL (schema-on-read)** que vimos nos bancos, só que aplicado a grandes repositórios.

---

## 🔄 ETL x ELT

Como o dado entra em cada um revela a diferença:

```
Data Warehouse → ETL:  Extract → TRANSFORM → Load
                       (limpa ANTES de guardar)

Data Lake      → ELT:  Extract → Load → TRANSFORM
                       (guarda cru, limpa DEPOIS)
```

- **ETL (warehouse):** transforma **antes** de carregar. Chega limpo.
- **ELT (lake):** carrega cru e transforma **depois**, só quando precisa. Mais flexível.

A ordem das letras (T antes ou depois do L) conta a história inteira.

---

## 🔗 Como eles trabalham juntos na vida real

Na prática, empresas grandes usam os dois em sequência:

```
Fontes (app, OLTP, logs, IoT, planilhas)
        │
        ▼
┌──────────────────┐
│   DATA LAKE (S3) │  recebe TUDO cru e barato (ELT)
└────────┬─────────┘
         │  processa e limpa o que interessa
         ▼
┌──────────────────┐
│  DATA WAREHOUSE  │  dados tratados para análise (BigQuery/Redshift)
└────────┬─────────┘
         │
         ▼
   BI / Dashboards / ML   →  decisões de negócio
```

O lake é a **entrada bruta e barata**; o warehouse é a **saída limpa e rápida**. Nem todo dado do lake vira warehouse, só o que tem valor analítico claro.

---

## ☁️ Na nuvem: os serviços

| Papel | AWS | Azure | GCP |
|---|---|---|---|
| **Data Warehouse** | Redshift | Synapse | BigQuery |
| **Data Lake** | S3 + Lake Formation | Data Lake Storage (ADLS) | Cloud Storage + BigLake |
| **Processar Big Data** | EMR (Spark/Hadoop), Glue | HDInsight, Databricks | Dataproc, Dataflow |
| **Streaming (velocidade)** | Kinesis | Event Hubs | Pub/Sub |

---

## 📚 Leituras

- **Martin Kleppmann, *Designing Data-Intensive Applications*** — a referência para processamento de dados em escala, batch x streaming, e os sistemas por trás de Big Data.
- **Silberschatz, *Database System Concepts*** — capítulo de Big Data e data warehousing.

> ⚠️ **Dados que mudam:** nomes de serviço e recursos de nuvem evoluem rápido (lakehouse, em especial, é área nova). Confirme na documentação oficial antes de citar em trabalho.

---

## 🧠 Perguntas para testar o entendimento

1. Por que dizer "Big Data é um banco de dados" está errado? O que ele é, então?
2. Explique **schema-on-write x schema-on-read** com a analogia da biblioteca e do lago.
3. Sua empresa quer guardar **todos** os logs, vídeos e cliques crus, baratinho, para o time de dados explorar depois. Lake ou Warehouse?
4. A diretoria quer um dashboard rápido de vendas por região. Lake ou Warehouse? Por quê?
5. Qual a diferença entre **ETL** e **ELT**, e qual combina com lake?
6. O que é um **"data swamp"** e como o Data Lakehouse tenta evitá-lo?
