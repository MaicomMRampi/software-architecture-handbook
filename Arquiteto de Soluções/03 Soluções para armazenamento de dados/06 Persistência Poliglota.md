# 🗂️ Persistência Poliglota (Polyglot Persistence)

> Você não escolhe **um** banco. Você usa o banco certo para cada necessidade do sistema. Postgres para a verdade, Elasticsearch para busca, Redis para velocidade, Neo4j para relações, S3 para arquivos. Cada um no seu papel.

**Trilha 3 e 4: Bancos de Dados, Armazenamento, Cloud e Integração** · Referências: *Designing Data-Intensive Applications* (Kleppmann) + *Database System Concepts* (Silberschatz)

---

## 📌 Sumário

- [O conceito](#-o-conceito)
- [Por que existe: o fim do "banco único"](#-por-que-existe-o-fim-do-banco-único)
- [Os especialistas](#-os-especialistas-quem-faz-o-quê)
- [Um e-commerce com todos eles](#-um-e-commerce-com-todos-eles)
- [Quem é a fonte da verdade](#-a-regra-de-ouro-quem-é-a-fonte-da-verdade)
- [Como sincronizar os bancos](#-o-desafio-central-sincronizar-os-bancos)
- [Exemplo de código (Node.js)](#-juntando-tudo-em-nodejs)
- [Os trade-offs (o lado ruim)](#-os-trade-offs-o-preço-da-poliglota)
- [Quando NÃO usar](#-quando-não-usar)
- [Livros para leitura](#-livros-para-leitura)

---

## 🎯 O conceito

**Persistência poliglota** é usar **múltiplas tecnologias de banco de dados** numa mesma aplicação, cada uma escolhida para o problema que ela resolve melhor. O termo vem de "poliglota" (quem fala várias línguas): o sistema "fala" vários bancos.

**Analogia:** uma **cozinha profissional**. Você não corta tudo com uma faca só. Tem a faca do chef, a de desossar, o pelador, a tesoura. Cada ferramenta é especialista numa tarefa. Tentar cortar tudo com uma faca só funciona em casa, mas num restaurante de verdade você usa a ferramenta certa para cada corte. Os bancos são as facas: cada um afiado para um tipo de dado.

---

## 🧩 Por que existe: o fim do "banco único"

Durante décadas, a resposta para "onde guardo os dados?" era uma só: **um banco relacional** (Oracle, SQL Server, Postgres). Tudo ia para lá, tabelas para tudo.

O problema é que, como vimos, **o relacional é ótimo para umas coisas e ruim para outras**:

| Necessidade | O relacional faz bem? |
|---|---|
| Transações com ACID (dinheiro, pedidos) | ✅ Excelente |
| Busca textual com relevância | ❌ Ruim (`LIKE` é lento e burro) |
| Leitura ultrarrápida repetida | ⚠️ Ok, mas não é memória |
| Percorrer muitas relações (amigo do amigo) | ❌ Péssimo (JOINs aninhados) |
| Guardar arquivos grandes (vídeo, imagem) | ❌ Incha o banco |

Forçar tudo num banco só é como **cortar pão com a faca de desossar**: dá pra fazer, mas é a ferramenta errada. A persistência poliglota nasce dessa percepção: **cada tipo de dado tem um banco que o serve melhor.**

---

## 🛠️ Os especialistas: quem faz o quê

A síntese de tudo que estudamos, cada banco no seu papel:

| Banco | Tipo | Especialista em | Analogia (cozinha) |
|---|---|---|---|
| **PostgreSQL** | Relacional (OLTP) | Dados estruturados + transações ACID | A faca do chef (uso geral, confiável) |
| **Elasticsearch** | Busca (documento) | Busca textual, relevância, logs | O ralador fino (desfaz o texto em pedaços pesquisáveis) |
| **Redis** | Cache (chave-valor, memória) | Velocidade, sessões, filas | O balcão à mão (o que você pega a toda hora) |
| **Neo4j** | Grafo | Relações e conexões | O desossador (segue a estrutura, as ligações) |
| **MongoDB** | Documento | Dados flexíveis, sem schema fixo | A tigela (aceita qualquer formato) |
| **S3 / Object Storage** | Armazenamento | Arquivos grandes (imagem, vídeo, PDF) | A despensa (guarda o volumoso, barato) |
| **Redshift / BigQuery** | Analítico (OLAP) | Análise de histórico, BI | A sala de planejamento (olha o todo) |

---

## 🛒 Um e-commerce com todos eles

A melhor forma de entender: um sistema real usando cada banco no momento certo.

```
                         ┌─────────────┐
                         │  API Node   │
                         │  (NestJS)   │
                         └──────┬──────┘
          ┌──────────┬─────────┼─────────┬──────────┬──────────┐
          ▼          ▼         ▼         ▼          ▼          ▼
    ┌──────────┐ ┌────────┐ ┌───────┐ ┌───────┐ ┌──────┐ ┌──────────┐
    │PostgreSQL│ │ Redis  │ │Elastic│ │ Neo4j │ │  S3  │ │ BigQuery │
    │  pedidos │ │ cache  │ │search │ │ recom.│ │ imgs │ │ análise  │
    │ usuários │ │sessões │ │ busca │ │       │ │      │ │   (BI)   │
    └──────────┘ └────────┘ └───────┘ └───────┘ └──────┘ └──────────┘
    fonte da     velocidade  barra de  "quem    arquivos  relatório
    verdade                  pesquisa  comprou           da diretoria
    (ACID)                             também")
```

**Seguindo a jornada de um usuário:**

1. **Faz login** → a sessão é guardada no **Redis** (rápido, com expiração).
2. **Busca "teclado gamer"** na barra → a busca vai ao **Elasticsearch** (relevância, tolera erro de digitação).
3. **Vê a página do produto** → os dados oficiais vêm do **PostgreSQL**; a imagem vem do **S3**; a 2ª visita é servida do **Redis** (cache).
4. **Vê "quem comprou também comprou"** → vem do **Neo4j** (grafo de relações).
5. **Finaliza a compra** → a transação é gravada no **PostgreSQL** com ACID (é dinheiro, não pode falhar).
6. **No fim do mês**, a diretoria analisa as vendas → no **BigQuery** (sem travar o banco de produção).

Um único clique do usuário pode tocar **três ou quatro bancos diferentes**, cada um fazendo o que faz de melhor.

---

## 👑 A regra de ouro: quem é a fonte da verdade

Com vários bancos, surge a pergunta: **se o dado está em vários lugares, qual deles está certo?**

A resposta é a regra mais importante da persistência poliglota:

> **Um banco é a fonte da verdade (source of truth). Os outros são cópias derivadas, otimizadas para um uso específico.**

Na prática, quase sempre:
- **PostgreSQL = fonte da verdade.** O dado oficial mora aqui.
- **Elasticsearch, Redis, Neo4j = cópias derivadas.** Se qualquer um deles for apagado, você consegue **reconstruir** a partir do Postgres.

**Analogia:** o Postgres é o **documento original** assinado em cartório. Os outros são **fotocópias** que você espalha para facilitar o trabalho. Se perder uma fotocópia, tira outra do original. Se perder o original, aí sim é problema.

Isso te dá segurança: o cache pode cair, o Elasticsearch pode corromper um índice, e o sistema continua íntegro, porque a verdade está a salvo no Postgres.

---

## 🔄 O desafio central: sincronizar os bancos

Se o dado muda no Postgres, as cópias (Elasticsearch, Redis, Neo4j) ficam **desatualizadas**. Manter todos em sincronia é **o maior desafio** da persistência poliglota. Três estratégias:

**1. Escrita dupla na aplicação (dual write) — o mais simples**
A aplicação escreve nos dois ao salvar.
```js
async criarProduto(dados) {
  const produto = await this.repo.save(dados);       // 1. verdade no Postgres
  await this.esClient.index({                         // 2. cópia no Elasticsearch
    index: 'produtos', id: String(produto.id), document: produto,
  });
  await this.redis.del(`produtos:lista`);             // 3. invalida o cache
  return produto;
}
```
Simples, mas **frágil**: se o passo 2 falhar e o 1 já passou, os bancos ficam dessincronizados.

**2. Change Data Capture (CDC) — o robusto**
Uma ferramenta (**Debezium**) "escuta" o log de transações do Postgres e **propaga as mudanças automaticamente** para os outros bancos. A aplicação só escreve no Postgres; o resto se atualiza sozinho. É o padrão em escala.

**3. Processamento assíncrono com fila**
A aplicação salva no Postgres e **publica um evento** numa fila (RabbitMQ, Kafka). Workers consomem o evento e atualizam os outros bancos. Desacopla e tolera falhas (a Trilha 4, Parte 2 — integração).

```js
async criarProduto(dados) {
  const produto = await this.repo.save(dados);     // verdade
  await this.queue.publish('produto.criado', produto); // evento → workers sincronizam
  return produto;
}
```

> **Importante:** como a sincronização costuma ser assíncrona, as cópias ficam **consistentes eventualmente** (consistência eventual), não no mesmo instante. O Elasticsearch pode levar 1 segundo para refletir o que o Postgres já tem. Isso é aceitável para busca, mas você precisa ter ciência (é o **teorema CAP** na prática).

---

## 💻 Juntando tudo em Node.js

Um serviço de produto usando quatro bancos, cada um no seu papel:

```js
import { Client as ESClient } from '@elastic/elasticsearch';
import Redis from 'ioredis';

class ProdutoService {
  constructor(repo, es, redis, s3) {
    this.repo = repo;      // PostgreSQL (TypeORM/Prisma)
    this.es = es;          // Elasticsearch
    this.redis = redis;    // Redis
    this.s3 = s3;          // S3
  }

  // ESCRITA: grava no Postgres (verdade) e espalha para as cópias
  async criar(dados, arquivoImagem) {
    const urlImagem = await this.s3.upload(arquivoImagem);      // arquivo → S3
    const produto = await this.repo.save({ ...dados, urlImagem }); // verdade → Postgres
    await this.es.index({ index: 'produtos', id: String(produto.id), document: produto });
    await this.redis.del('produtos:destaque');                 // invalida cache
    return produto;
  }

  // BUSCA: só Elasticsearch
  async buscar(termo) {
    const r = await this.es.search({ index: 'produtos', query: { match: { nome: termo } } });
    return r.hits.hits.map(h => h._source);
  }

  // LEITURA POR ID: tenta o cache, senão vai ao Postgres
  async porId(id) {
    const cache = await this.redis.get(`produto:${id}`);
    if (cache) return JSON.parse(cache);                        // HIT
    const produto = await this.repo.findOne(id);               // MISS → verdade
    await this.redis.set(`produto:${id}`, JSON.stringify(produto), 'EX', 300);
    return produto;
  }
}
```

Repare: **a mesma entidade "produto" vive em quatro lugares**, cada um servindo um tipo de acesso. O código orquestra qual banco chamar em cada operação.

---

## ⚖️ Os trade-offs (o preço da poliglota)

Não é mágica. Usar vários bancos tem um custo real, e saber disso é o que separa o júnior do arquiteto:

| Vantagem | Custo |
|---|---|
| Cada operação usa o banco ideal (performance) | **Complexidade**: mais peças para manter, monitorar, atualizar |
| Escala cada parte separadamente | **Sincronização**: manter as cópias alinhadas é difícil |
| Flexibilidade para crescer | **Consistência eventual**: as cópias atrasam em relação à verdade |
| Resiliência (cópia cai, verdade continua) | **Custo operacional**: mais infra, mais conhecimento na equipe |
| | **Mais pontos de falha**: cada banco pode quebrar |

**Analogia:** ter 7 facas especializadas corta melhor, mas também são 7 facas para lavar, afiar e guardar. Em casa, uma faca boa resolve. Num restaurante movimentado, vale o esforço.

---

## 🚫 Quando NÃO usar

A persistência poliglota é poderosa, mas **não é para todo projeto**. Evite se:

- O sistema é **pequeno ou médio**: um PostgreSQL bem usado resolve 90% dos casos. Ele até faz busca textual (`tsvector`), guarda JSON (`JSONB`) e tem tipos geográficos. **Não adicione um banco sem um problema concreto que o justifique.**
- A **equipe é pequena**: cada banco novo é mais uma coisa para dominar e operar.
- Você está **começando**: suba com o Postgres só, e adicione especialistas **quando a dor aparecer** (busca lenta → Elasticsearch; banco sobrecarregado → Redis).

> **O conselho de arquiteto:** comece simples (só Postgres) e evolua para poliglota **por necessidade comprovada**, não por modismo. Adicionar Elasticsearch, Redis e Neo4j "porque é legal" é overengineering. A melhor arquitetura é a mais simples que resolve o problema real.

---

## 📚 Livros para leitura

| Livro | Por quê |
|---|---|
| **Designing Data-Intensive Applications** (Martin Kleppmann) | **A referência.** Já está na sua Trilha 4. Trata exatamente de combinar sistemas de dados, sincronização, CDC e consistência. Leitura obrigatória para este tema |
| **NoSQL Distilled** (Pramod Sadalage & Martin Fowler) | Foi o livro que popularizou o termo "polyglot persistence". Curto e direto sobre quando usar cada tipo de banco |
| **Database System Concepts** (Silberschatz) | O livro da sua Trilha 3, para a base relacional e de transações |
| **Software Architecture: The Hard Parts** (Ford et al.) | O livro da sua Trilha 5. Trata das decisões difíceis de quebrar e distribuir dados entre serviços |

O mais direto ao ponto é o **NoSQL Distilled** (do Martin Fowler), que é justamente sobre escolher o banco certo. E o **Kleppmann** para a profundidade.

---

## 🧠 Perguntas para testar o entendimento

1. O que é persistência poliglota? Explique com a analogia da cozinha.
2. Num e-commerce, qual banco você usaria para: (a) o login, (b) a barra de busca, (c) finalizar a compra, (d) "quem comprou também comprou", (e) a foto do produto?
3. O que significa "fonte da verdade" e por que normalmente é o PostgreSQL?
4. Qual o maior desafio de usar vários bancos, e cite uma estratégia para resolvê-lo.
5. Seu colega quer adicionar Elasticsearch, Redis e Neo4j num sistema novo que ainda tem 50 usuários. O que você argumenta?
6. O que é **CDC** e por que ele é mais robusto que a escrita dupla na aplicação?
