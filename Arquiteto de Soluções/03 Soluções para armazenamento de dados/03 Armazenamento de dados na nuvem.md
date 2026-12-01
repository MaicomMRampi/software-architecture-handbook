# ☁️🗄️ Armazenamento e Bancos de Dados na Nuvem

> Os conceitos você já conhece (OLTP, OLAP, SQL, NoSQL, block/file/object). Aqui você descobre **como cada um se chama** na AWS, na Azure e no GCP, e quando usar.

**Trilha 4: Cloud, Integração e Segurança** · Referência: *Cloud Computing: Concepts, Technology & Architecture* (Thomas Erl)

---

## 📌 Sumário

- [A ideia: serviços gerenciados](#-a-ideia-serviços-gerenciados-managed)
- [O mapa completo](#-o-mapa-completo)
- [1. Bancos transacionais (OLTP) na nuvem](#-1-bancos-transacionais-oltp-na-nuvem)
- [2. Bancos analíticos (OLAP) na nuvem](#-2-bancos-analíticos-olap-na-nuvem)
- [3. Bancos NoSQL na nuvem](#-3-bancos-nosql-na-nuvem)
- [4. Cache na nuvem](#-4-cache-na-nuvem)
- [5. Armazenamento de arquivos (block, file, object)](#-5-armazenamento-de-arquivos-block-file-object)
- [Tabela mestra AWS x Azure x GCP](#-tabela-mestra-aws-x-azure-x-gcp)
- [Gerenciado x autogerenciado](#-gerenciado-x-autogerenciado-o-trade-off)
- [No seu dia a dia](#-no-seu-dia-a-dia-node-nestjs-postgresql)
- [Leituras](#-leituras)

---

## 🎯 A ideia: serviços gerenciados (managed)

Na nuvem, você quase nunca instala um PostgreSQL numa máquina crua. Em vez disso, usa um **serviço gerenciado**: o provedor cuida de instalação, backups, atualizações de segurança, réplicas e recuperação de falhas. Você só usa o banco.

**Analogia:** rodar um banco numa VM (EC2) é ter **carro próprio** (você abastece, troca óleo, leva na revisão). Um banco gerenciado é ter **carro por assinatura**: você só dirige, a manutenção é de outro.

A grande sacada: **os conceitos não mudam**. Um "banco relacional transacional com ACID" continua sendo isso. O que muda é o **nome comercial** e quem opera. Este README é, no fundo, um **dicionário de tradução** entre o conceito e o nome na nuvem.

---

## 🗺️ O mapa completo

```
                    DADOS NA NUVEM
                          │
        ┌─────────────────┼──────────────────┬──────────────────┐
        │                 │                  │                  │
   TRANSACIONAL      ANALÍTICO           NoSQL             ARQUIVOS
      (OLTP)          (OLAP)                                (storage)
        │                 │                  │                  │
   relacional        data warehouse     documento/KV/      block / file /
   gerenciado                           coluna/grafo         object
        │                 │                  │                  │
   AWS: RDS,         AWS: Redshift      AWS: DynamoDB      AWS: EBS / EFS / S3
   Aurora            Azure: Synapse     Azure: Cosmos DB   Azure: Disk/Files/Blob
   Azure: SQL DB     GCP: BigQuery      GCP: Firestore     GCP: PD/Filestore/GCS
   GCP: Cloud SQL
```

---

## ⚡ 1. Bancos transacionais (OLTP) na nuvem

São os **relacionais gerenciados**: o seu PostgreSQL/MySQL, mas operado pelo provedor. É o que você mais vai usar.

**Analogia:** o mesmo caixa de supermercado de antes, só que agora o supermercado é alugado e já vem com caixa, segurança e gerador. Você só opera.

| Provedor | Serviço | O que é |
|---|---|---|
| **AWS** | **RDS** (Relational Database Service) | Roda PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, gerenciados |
| **AWS** | **Aurora** | Versão da AWS, compatível com PostgreSQL/MySQL, mais rápida e escalável |
| **Azure** | **Azure SQL Database** | SQL Server gerenciado |
| **Azure** | **Azure Database for PostgreSQL / MySQL** | Postgres e MySQL gerenciados |
| **GCP** | **Cloud SQL** | PostgreSQL, MySQL, SQL Server gerenciados |
| **GCP** | **AlloyDB / Spanner** | Postgres turbinado (AlloyDB) e NewSQL global (Spanner) |

**Para você:** o **RDS PostgreSQL** (AWS) ou o **Cloud SQL PostgreSQL** (GCP) são o destino natural do banco da sua aplicação quando ela vai para a nuvem. Você troca o `localhost` da sua connection string pelo endpoint do RDS, e pronto: backups automáticos, réplica de leitura, failover.

> **Aurora vale uma nota:** é o "PostgreSQL da AWS". Fala o mesmo protocolo (seu código NestJS nem percebe a diferença), mas a AWS reescreveu o armazenamento por baixo para ser mais rápido e escalar melhor. É o OLTP premium da AWS.

---

## 📊 2. Bancos analíticos (OLAP) na nuvem

São os **data warehouses gerenciados**: feitos para analisar bilhões de linhas de histórico. É onde a diretoria roda relatório sem travar o banco de produção.

**Analogia:** o departamento de inteligência da rede, agora num prédio alugado e sob demanda: liga quando precisa processar, desliga quando acaba.

| Provedor | Serviço | O que é |
|---|---|---|
| **AWS** | **Redshift** | Data warehouse para análise em escala |
| **Azure** | **Synapse Analytics** | Data warehouse + analytics (ex-SQL Data Warehouse) |
| **GCP** | **BigQuery** | Data warehouse serverless; você só manda a query |

**Destaque do BigQuery:** é **serverless**. Você não provisiona servidor nenhum; manda uma query SQL sobre terabytes e paga pelo que processou. É o queridinho para BI e análise de grandes volumes.

---

## 🧩 3. Bancos NoSQL na nuvem

Os quatro tipos de NoSQL (documento, chave-valor, coluna, grafo) também têm versões gerenciadas.

| Provedor | Serviço | Tipo |
|---|---|---|
| **AWS** | **DynamoDB** | Chave-valor / documento, escala massiva |
| **AWS** | **DocumentDB** | Compatível com MongoDB |
| **AWS** | **Neptune** | Grafo |
| **AWS** | **Keyspaces** | Compatível com Cassandra (coluna) |
| **Azure** | **Cosmos DB** | Multimodelo (documento, chave-valor, grafo, coluna) num só serviço |
| **GCP** | **Firestore** | Documento |
| **GCP** | **Bigtable** | Coluna, escala massiva |

**Destaques:**
- **DynamoDB (AWS):** chave-valor/documento serverless, escala para milhões de requisições sem você gerenciar nada. Carrinho de compras, sessões, dados de altíssimo volume.
- **Cosmos DB (Azure):** interessante porque é **multimodelo**: um serviço que atende os quatro tipos de NoSQL, com distribuição global.

---

## ⚡ 4. Cache na nuvem

O cache em memória (Redis) também vira serviço gerenciado. Serve de camada rápida na frente do banco.

| Provedor | Serviço |
|---|---|
| **AWS** | **ElastiCache** (Redis ou Memcached) |
| **Azure** | **Azure Cache for Redis** |
| **GCP** | **Memorystore** |

**Padrão comum:** RDS PostgreSQL (fonte da verdade, ACID) **+** ElastiCache Redis (cache rápido na frente). Consistência onde importa, velocidade onde dá.

---

## 📦 5. Armazenamento de arquivos (block, file, object)

Aqui não são bancos, são os **três tipos de armazenamento cru** que vimos antes. Na nuvem:

| Tipo | AWS | Azure | GCP | Uso |
|---|---|---|---|---|
| **Block** (disco de VM/banco) | **EBS** | Managed Disks | Persistent Disk | Disco onde o RDS/EC2 grava |
| **File** (pasta compartilhada) | **EFS** | Azure Files | Filestore | NFS entre máquinas |
| **Object** (mídia, backup) | **S3** | Blob Storage | Cloud Storage | Imagens, PDFs, vídeos, backups |

**Lembrete do padrão que você já domina:** a imagem vai para o **S3** (object), e no banco relacional você guarda só a **URL/chave**. Na nuvem isso é a regra.

---

## 📋 Tabela mestra AWS x Azure x GCP

O "dicionário" completo para consulta rápida:

| Conceito | AWS | Azure | GCP |
|---|---|---|---|
| **Relacional (OLTP)** | RDS / Aurora | Azure SQL / DB for PostgreSQL | Cloud SQL / AlloyDB |
| **NewSQL global** | Aurora (limitado) | Cosmos DB (SQL API) | **Spanner** |
| **Data warehouse (OLAP)** | Redshift | Synapse | **BigQuery** |
| **NoSQL documento/KV** | DynamoDB | Cosmos DB | Firestore |
| **NoSQL compatível Mongo** | DocumentDB | Cosmos DB (Mongo API) | — |
| **NoSQL coluna** | Keyspaces | Cosmos DB (Cassandra API) | Bigtable |
| **NoSQL grafo** | Neptune | Cosmos DB (Gremlin API) | — |
| **Cache** | ElastiCache | Cache for Redis | Memorystore |
| **Block storage** | EBS | Managed Disks | Persistent Disk |
| **File storage** | EFS | Azure Files | Filestore |
| **Object storage** | S3 | Blob Storage | Cloud Storage |

> **Como estudar isso:** não decore os três. Aprenda **os nomes da AWS** (mais cobrados e mais usados) e entenda **o conceito**. Os equivalentes de Azure e GCP você consulta nesta tabela quando precisar.

---

## ⚖️ Gerenciado x autogerenciado: o trade-off

Você pode rodar um banco de dois jeitos na nuvem. É uma decisão de arquitetura clássica:

| | Autogerenciado (banco numa VM/EC2) | Gerenciado (RDS, Cloud SQL...) |
|---|---|---|
| **Controle** | Total (versão, extensões, tuning fino) | Limitado ao que o provedor libera |
| **Trabalho operacional** | Todo seu (backup, patch, réplica, failover) | Do provedor |
| **Custo** | Instância mais barata | Mais caro, mas inclui a operação |
| **Risco** | Você erra, você conserta | Menos chance de erro humano |
| **Quando usar** | Necessidade muito específica, equipe de infra | Quase sempre: foca no produto, não na operação |

**Regra de bolso:** prefira **gerenciado**. O tempo que você gastaria cuidando de backup, atualização e réplica vale mais no produto. Só vá para autogerenciado com um motivo forte e específico.

---

## 💻 No seu dia a dia (Node, NestJS, PostgreSQL)

| O que você faz hoje | O equivalente na nuvem |
|---|---|
| PostgreSQL no `localhost` ou Docker | **RDS PostgreSQL** (AWS) ou **Cloud SQL** (GCP) |
| Trocar a connection string | Só muda o host: aponta para o endpoint do RDS |
| Redis para cache | **ElastiCache** |
| Salvar imagem/PDF em disco | **S3** (e guardar a URL no RDS) |
| Relatório pesado travando o banco | Jogar a análise para o **Redshift/BigQuery** |
| Backup manual do banco | Automático e point-in-time no RDS |

**O caminho típico de migração para a nuvem** de um sistema como o seu:
```
1. App (NestJS/Node)        →  Elastic Beanstalk, App Runner ou ECS
2. Banco (PostgreSQL)       →  RDS PostgreSQL
3. Cache                    →  ElastiCache Redis
4. Arquivos/uploads         →  S3
5. (futuro) análise/BI      →  Redshift ou BigQuery
```

Repare que o seu código quase não muda: você troca endereços (connection strings, endpoints) e tira a responsabilidade de operar cada peça. Isso é o valor da nuvem gerenciada.

---

## 📚 Leituras

- **Thomas Erl, *Cloud Computing*** — mecanismos de nuvem: storage, database-as-a-service e os modelos de entrega.
- Documentação oficial de cada serviço (AWS RDS, BigQuery, Azure SQL...).

> ⚠️ **Dados que mudam:** nomes de serviço, limites e preços evoluem. Para números ou comparações em trabalho da pós, confirme na documentação oficial do provedor na data.

---

## 🧠 Perguntas para testar o entendimento

1. Na AWS, qual serviço você usaria para o **banco transacional** da sua aplicação, e qual para **análise de histórico**?
2. Qual a diferença entre rodar o PostgreSQL numa **EC2** e usar o **RDS**? Cite um prós e um contra de cada.
3. O que é o **Aurora** e por que seu código NestJS não precisaria mudar para usá-lo?
4. Monte o "stack na nuvem" de uma aplicação com API Node, banco relacional, cache e upload de imagens, nomeando o serviço AWS de cada peça.
5. Por que o **BigQuery** ser "serverless" é uma vantagem para análise?
