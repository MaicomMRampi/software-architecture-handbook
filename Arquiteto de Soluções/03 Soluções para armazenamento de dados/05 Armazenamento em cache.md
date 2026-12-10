# ⚡ Banco de Dados de Cache

> Uma camada rápida, em memória, na frente do banco principal. Guarda o que é pedido com frequência para não ir buscar no disco toda vez. Aqui: o que é, as estratégias, as armadilhas e como se chama na nuvem.

**Trilha 3 e 4: Bancos de Dados, Armazenamento e Cloud** · Referência: *Designing Data-Intensive Applications* (Kleppmann)

---

## 📌 Sumário

- [O que é cache, de verdade](#-o-que-é-cache-de-verdade)
- [Por que é tão rápido: memória x disco](#-por-que-é-tão-rápido-memória-x-disco)
- [Onde existe cache (está em todo lugar)](#-onde-existe-cache-está-em-todo-lugar)
- [As ferramentas: Redis e Memcached](#-as-ferramentas-redis-e-memcached)
- [Estratégias de cache](#-estratégias-de-cache-os-padrões)
- [TTL e invalidação](#-ttl-e-invalidação-o-problema-difícil)
- [As três armadilhas clássicas](#-as-três-armadilhas-clássicas)
- [Na nuvem: como é chamado](#-na-nuvem-como-é-chamado)
- [No seu dia a dia](#-no-seu-dia-a-dia-node-nestjs)
- [Leituras](#-leituras)

---

## 🎯 O que é cache, de verdade

Cache é um **armazenamento temporário e rápido** que guarda cópias de dados pedidos com frequência, para devolvê-los sem precisar refazer o trabalho caro (ir ao banco, chamar uma API, recalcular algo).

**Analogia:** a sua **bancada de cozinha**. O estoque de verdade está na despensa e na geladeira (o banco de dados). Mas o sal, o azeite e o que você usa a toda hora ficam **na bancada, à mão**. Você não vai até a despensa a cada pitada. A bancada é pequena e não guarda tudo, mas o que está nela você pega instantaneamente.

Três ideias saem dessa analogia e definem o cache:
- é **rápido de acessar** (está à mão);
- é **pequeno** (não cabe tudo, só o mais usado);
- é uma **cópia** (a verdade continua na despensa).

**Ponto importante:** um banco de cache como o Redis é um banco **chave-valor em memória**. Ele não substitui o seu PostgreSQL; ele fica **na frente** dele.

---

## 🚀 Por que é tão rápido: memória x disco

O cache vive na **memória RAM**, não no disco. E a diferença de velocidade é brutal:

| Camada | Tempo de acesso aproximado |
|---|---|
| Memória RAM (cache) | ~100 nanossegundos |
| Disco SSD (banco) | ~100 microssegundos (1.000x mais lento) |
| Rede / outra API | milissegundos (milhões de vezes mais lento) |

**Analogia do tempo:** se pegar da memória fosse **1 segundo**, pegar do SSD seria quase **17 minutos**, e chamar uma API pela rede poderia ser **horas**. É por isso que uma leitura do Redis é quase instantânea e tira um peso enorme do banco.

O preço disso: a RAM é **mais cara e volátil** (se o servidor desligar, some). Por isso o cache guarda só o essencial e aceita perder, é só uma cópia.

---

## 🌍 Onde existe cache (está em todo lugar)

Antes de falar do Redis, vale ver que cache é um **conceito universal**, não só uma ferramenta:

```
Navegador (cache de imagens, CSS)
   │
CDN (Cloudflare guarda cópias perto do usuário)
   │
Aplicação (cache em memória do processo Node)
   │
Cache distribuído (Redis / Memcached)  ← o foco deste README
   │
Banco de dados (tem seu próprio cache interno)
   │
CPU (L1, L2, L3 — cache de hardware)
```

A mesma ideia em todas as camadas: **guardar o que foi pedido perto de quem pede**, para não repetir trabalho.

---

## 🛠️ As ferramentas: Redis e Memcached

Os dois bancos de cache distribuído mais usados:

### Redis (o mais popular)
Banco chave-valor em memória, mas com **superpoderes**: além de texto, guarda **estruturas de dados** (listas, conjuntos, hashes, sorted sets), faz **pub/sub**, filas, e pode até **persistir em disco**.

- **Analogia:** uma bancada de cozinha **muito bem equipada**, com divisórias e organizadores.
- **Usos:** cache, sessões, filas (BullMQ), rankings em tempo real, rate limiting, pub/sub.

### Memcached (o minimalista)
Só faz uma coisa, e faz muito bem: **chave → valor** em memória. Sem estruturas, sem persistência.

- **Analogia:** uma bancada **simples e rápida**, sem firulas.
- **Usos:** cache puro e simples, quando você não precisa de nada além de guardar e pegar.

| | Redis | Memcached |
|---|---|---|
| Estruturas de dados | Várias (lista, set, hash...) | Só chave-valor |
| Persistência em disco | Sim (opcional) | Não |
| Pub/Sub, filas | Sim | Não |
| Simplicidade | Mais recursos | Mais simples |
| **Escolha** | Padrão para quase tudo | Cache puro e básico |

> Na dúvida, **Redis**. Ele faz o que o Memcached faz e muito mais, e é o padrão do mercado hoje.

---

## 🔄 Estratégias de cache (os padrões)

Como o cache e o banco conversam? Existem padrões, e isso é decisão de arquitetura.

### Cache-Aside (Lazy Loading) — o mais comum
A aplicação gerencia o cache. Só guarda quando alguém pede.

```
1. App pede o dado ao cache
2. Está no cache? (cache HIT)  → devolve na hora ✅
3. Não está? (cache MISS)      → busca no banco,
                                  guarda no cache,
                                  devolve
```

- **Analogia:** você só põe o azeite na bancada **na primeira vez** que precisa dele.
- **Prós:** só guarda o que é realmente usado. **Contras:** a primeira requisição é lenta (o "cache miss").

### Write-Through
Toda escrita vai **ao cache e ao banco ao mesmo tempo**.
- **Prós:** o cache nunca fica desatualizado. **Contras:** toda escrita fica um pouco mais lenta.

### Write-Behind (Write-Back)
Escreve no cache na hora e no banco **depois**, em lote.
- **Prós:** escrita rapidíssima. **Contras:** risco de perder dados se o cache cair antes de gravar no banco.

**O termo que você precisa saber:**
- **Cache HIT:** o dado estava no cache (rápido). 🎯
- **Cache MISS:** não estava, teve que ir ao banco (lento).
- **Hit ratio:** a % de HITs. Quanto maior, melhor o cache está trabalhando.

---

## ⏳ TTL e invalidação: o problema difícil

Há uma frase famosa na computação: *"as duas coisas mais difíceis são invalidar cache e nomear coisas."* O desafio do cache é: **quando o dado do cache está velho?**

**TTL (Time To Live):** você define um prazo de validade. Depois dele, o dado some do cache sozinho e é buscado de novo.

```js
// guarda o produto no cache por 5 minutos
await redis.set('produto:123', JSON.stringify(produto), 'EX', 300);
```

- **TTL curto:** dados sempre frescos, mas o banco é consultado mais vezes.
- **TTL longo:** mais rápido e alivia o banco, mas o dado pode ficar **desatualizado** (stale).

**Invalidação ativa:** quando o dado muda, você **apaga** a chave do cache na hora, para forçar uma busca nova.

```js
// quando o produto 123 é atualizado:
await db.update(produto);
await redis.del('produto:123');  // invalida o cache
```

É o mesmo problema do **TTL do DNS** que você estudou: um valor em cache pode estar velho, e o equilíbrio entre "fresco" e "rápido" é sempre um trade-off.

---

## ⚠️ As três armadilhas clássicas

Problemas reais de produção que caem em entrevista:

| Problema | O que é | Como evitar |
|---|---|---|
| **Cache stampede** (debandada) | Uma chave popular expira e **milhares de requisições** batem no banco ao mesmo tempo | "Lock" para só uma requisição recarregar, ou TTL com variação aleatória |
| **Cache penetration** (penetração) | Pedidos por dados que **não existem** passam direto pelo cache e batem no banco toda vez | Cachear também o "não existe" (valor nulo) |
| **Dados stale** (velhos) | O cache serve um dado que já mudou no banco | TTL adequado + invalidação ativa na escrita |

**Analogia do cache stampede:** o azeite da bancada acaba na hora do rush, e **todos os cozinheiros correm para a despensa ao mesmo tempo**, criando um engarrafamento. A solução é mandar **um só** buscar enquanto os outros esperam.

---

## ☁️ Na nuvem: como é chamado

O cache também vira serviço gerenciado. Você não instala Redis numa máquina; o provedor opera para você.

| Provedor | Serviço | O que é |
|---|---|---|
| **AWS** | **ElastiCache** | Redis ou Memcached gerenciados |
| **AWS** | **MemoryDB** | Redis gerenciado **com durabilidade** (serve como banco, não só cache) |
| **Azure** | **Azure Cache for Redis** | Redis gerenciado |
| **GCP** | **Memorystore** | Redis ou Memcached gerenciados |

**Para você:** na AWS, o nome a decorar é **ElastiCache**. É o Redis/Memcached operado pela AWS, que você coloca na frente do seu RDS.

> **Diferença útil:** o **ElastiCache** é cache (pode perder dados). O **MemoryDB** é um Redis durável, pensado para quando você quer a velocidade da memória **e** não pode perder o dado. Saber essa distinção impressiona em entrevista.

---

## 💻 No seu dia a dia (Node, NestJS)

| Situação | Como o cache ajuda |
|---|---|
| Endpoint que faz query pesada toda hora | Cacheia o resultado por alguns minutos; o banco respira |
| Sessão de usuário logado | Guarda a sessão no Redis (rápido, com TTL automático) |
| Rate limiting (limitar requisições) | Conta requisições por IP no Redis |
| Fila de tarefas em background | BullMQ usa Redis por baixo |
| Dados que quase não mudam (ex.: lista de estados) | TTL longo, quase sempre cache HIT |

**No NestJS**, existe o `CacheModule` que abstrai isso, e você aponta para o Redis:

```ts
// conceito: busca no cache, se não achar vai ao banco e guarda
async getProduto(id: number) {
  const cacheado = await this.cache.get(`produto:${id}`);
  if (cacheado) return cacheado;              // HIT

  const produto = await this.repo.findOne(id); // MISS → banco
  await this.cache.set(`produto:${id}`, produto, 300); // guarda por 5 min
  return produto;
}
```

**O padrão de ouro na sua stack:**
```
API NestJS  →  Redis (ElastiCache)  →  PostgreSQL (RDS)
                cache na frente         fonte da verdade
```
O Redis absorve a maioria das leituras repetidas; o Postgres só é consultado quando o cache não tem o dado. Resultado: respostas mais rápidas e banco menos sobrecarregado.

> **Regra de ouro:** o cache é uma **otimização**, não a fonte da verdade. A aplicação tem que funcionar (mais devagar) mesmo se o cache cair inteiro. Nunca guarde no cache algo que **só** existe lá, a não ser que use um serviço durável como o MemoryDB.

---

## 📚 Leituras

- **Martin Kleppmann, *Designing Data-Intensive Applications*** — capítulos sobre sistemas de armazenamento e os trade-offs de consistência, que fundamentam o problema de invalidação de cache.
- Documentação oficial do Redis e do AWS ElastiCache.

> ⚠️ **Dados que mudam:** números de latência são ordens de grandeza aproximadas para dar intuição, não valores exatos; e nomes/recursos de serviços de nuvem evoluem. Confirme na fonte oficial para citar em trabalho.

---

## 🧠 Perguntas para testar o entendimento

1. Por que o cache é tão mais rápido que o banco? Onde ele guarda os dados?
2. Explique **cache HIT** e **cache MISS** com a analogia da bancada de cozinha.
3. O que é **TTL** e qual o trade-off entre um TTL curto e um longo?
4. Descreva a estratégia **cache-aside** em três passos.
5. O que é um **cache stampede** e como você evitaria?
6. Na AWS, qual serviço você usa para cache? E qual a diferença entre ElastiCache e MemoryDB?
7. Por que o cache "nunca deve ser a fonte da verdade"?
