# 🛡️ RTO e RPO — Recuperação de Desastres

> Duas perguntas que todo sistema precisa responder antes de um desastre acontecer: "quanto tempo posso ficar fora do ar?" (RTO) e "quanto dado posso perder?" (RPO). As respostas definem quanto você investe em backup e redundância.

**Trilha 4 e 5: Cloud, Segurança e Arquitetura** · Referências: AWS Well-Architected (pilar de Confiabilidade) + *Software Architecture: The Hard Parts* (Ford et al.)

---

## 📌 Sumário

- [O cenário: o desastre](#-o-cenário-o-desastre)
- [RPO: quanto dado posso perder](#-rpo-recovery-point-objective-quanto-dado-posso-perder)
- [RTO: quanto tempo posso ficar fora](#-rto-recovery-time-objective-quanto-tempo-posso-ficar-fora)
- [A analogia que junta os dois](#-a-analogia-que-junta-os-dois)
- [RTO x RPO lado a lado](#-rto-x-rpo-lado-a-lado)
- [Como o RPO define sua estratégia de backup](#-como-o-rpo-define-sua-estratégia-de-backup)
- [Como o RTO define sua estratégia de infra](#-como-o-rto-define-sua-estratégia-de-infra)
- [Quanto menor, mais caro](#-a-lei-fundamental-quanto-menor-mais-caro)
- [Conceitos relacionados](#-conceitos-relacionados-que-caem-junto)
- [Na prática](#-na-prática-postgresql-e-node)
- [Livros para leitura](#-livros-para-leitura)

---

## 💥 O cenário: o desastre

São 14h de uma terça. O servidor do seu sistema **morre**: pode ser um HD queimado, um datacenter que pegou fogo, um `DROP TABLE` acidental, um ransomware. Os dados e a aplicação **ficaram indisponíveis**.

Duas perguntas aparecem imediatamente:
1. **Quanto dado a gente perdeu?** (o que foi feito desde o último backup sumiu)
2. **Quanto tempo vamos ficar fora do ar até voltar?**

**RPO responde a primeira. RTO responde a segunda.** Esses dois números são definidos **antes** do desastre, no projeto do sistema, e guiam todo o investimento em backup e redundância.

---

## 📍 RPO (Recovery Point Objective): quanto dado posso perder

**O que é:** o **máximo de dados que você aceita perder**, medido em **tempo**. É a distância aceitável entre o momento do desastre e o último backup bom.

**Pense assim:** se você faz backup **a cada 6 horas** e o desastre acontece às 14h, o último backup foi às 12h. Você perde **2 horas de dados** (tudo entre 12h e 14h sumiu). Se o seu RPO é "no máximo 6 horas", está dentro do aceitável.

```
   último backup                        DESASTRE
        │                                  │
   ─────●──────────────────────────────────●──────▶ tempo
        12h                                14h
        └──────────── RPO = 2h ────────────┘
           (dados perdidos nesse intervalo)
```

**A pergunta que o RPO responde:** "se tudo cair agora, até que ponto no passado eu consigo recuperar?"

| RPO | Significa | Exemplo de sistema |
|---|---|---|
| **0 (zero)** | Não posso perder **nenhum** dado | Banco, Pix, bolsa de valores |
| **Minutos** | Posso perder poucos minutos | E-commerce, SaaS |
| **Horas** | Posso perder algumas horas | Blog, sistema interno |
| **Dias** | Posso perder até um dia | Dados que mudam pouco |

**O RPO define a frequência do backup.** RPO de 1 hora → backup (ou replicação) a cada hora, no máximo.

---

## ⏱️ RTO (Recovery Time Objective): quanto tempo posso ficar fora

**O que é:** o **máximo de tempo que o sistema pode ficar indisponível** até voltar a funcionar. É a duração aceitável da "pane".

**Pense assim:** o desastre foi às 14h. Se o seu RTO é "no máximo 1 hora", o sistema **precisa estar no ar de novo até as 15h**. Esse tempo inclui detectar o problema, restaurar o backup, subir a infra e validar.

```
   DESASTRE                         sistema de volta
      │                                    │
  ────●────────────────────────────────────●──────▶ tempo
     14h                                   15h
      └─────────────── RTO = 1h ───────────┘
           (tempo fora do ar / downtime)
```

**A pergunta que o RTO responde:** "quanto tempo até eu voltar a funcionar?"

| RTO | Significa | O que exige |
|---|---|---|
| **0 / segundos** | Praticamente sem downtime | Infra redundante, failover automático |
| **Minutos** | Volta rápido | Réplica pronta para assumir |
| **Horas** | Volta no mesmo dia | Restaurar backup num servidor novo |
| **Dias** | Tolerável ficar fora | Montar tudo do zero |

**O RTO define sua estratégia de infraestrutura.** RTO de segundos → você precisa de servidores redundantes já rodando.

---

## 🎬 A analogia que junta os dois

Imagine que você está **escrevendo um trabalho importante no computador** e ele **trava e desliga**.

- **RPO = quanto do texto você perdeu.** Se você salvava a cada 10 minutos, perdeu no máximo 10 minutos de escrita. Se o Word salva automático a cada 30 segundos, perdeu 30 segundos. **O RPO é sobre o salvamento (backup).**

- **RTO = quanto tempo até você voltar a escrever.** Se você tem um notebook reserva ligado do lado, volta em 1 minuto. Se precisa comprar outro computador, volta em dias. **O RTO é sobre ter infra de reserva pronta.**

Os dois são independentes: você pode perder pouco texto (RPO baixo) mas demorar a voltar (RTO alto), ou vice-versa. Um bom plano de recuperação cuida dos dois.

---

## ⚖️ RTO x RPO lado a lado

| | RPO | RTO |
|---|---|---|
| **Pergunta** | Quanto dado posso perder? | Quanto tempo posso ficar fora? |
| **Mede** | Dados perdidos (em tempo) | Tempo de indisponibilidade |
| **Olha para** | O **passado** (desde o último backup) | O **futuro** (até voltar ao ar) |
| **Define** | Frequência de backup/replicação | Estratégia de redundância/failover |
| **"Zero" significa** | Não perder nenhum dado | Não ter downtime |

**A sacada para nunca mais confundir:**
- **RP**O → **P** de **Ponto** no passado (até onde recupero). É sobre **dado**.
- **RT**O → **T** de **Tempo** até voltar. É sobre **downtime**.

---

## 💾 Como o RPO define sua estratégia de backup

Quanto menor o RPO exigido, mais "fresco" precisa ser o backup:

| RPO exigido | Estratégia |
|---|---|
| Dias | Backup diário (dump noturno) |
| Horas | Backups frequentes ao longo do dia |
| Minutos | **Point-in-time recovery** (PITR): o banco guarda um log contínuo de mudanças |
| Zero | **Replicação síncrona**: cada escrita vai para uma réplica antes de confirmar |

No PostgreSQL, por exemplo, o **WAL (Write-Ahead Log)** permite recuperação ponto-no-tempo: você restaura o último backup completo e "reaplica" o log até o segundo exato antes do desastre. Isso leva o RPO perto de zero.

---

## 🏗️ Como o RTO define sua estratégia de infra

Quanto menor o RTO exigido, mais infra de reserva você precisa ter **pronta**:

| RTO exigido | Estratégia (nome no mercado) |
|---|---|
| Dias | **Backup & Restore**: restaura tudo num servidor novo quando precisar |
| Horas | **Pilot Light**: uma versão mínima da infra fica "no modo piloto", pronta para crescer |
| Minutos | **Warm Standby**: uma cópia reduzida já rodando, escala quando assume |
| Segundos | **Hot Standby / Multi-Site**: cópia completa rodando em paralelo, failover automático |

**Analogia:** é a diferença entre ter um **pneu estepe no porta-malas** (barato, mas você para para trocar — RTO alto) e ter um **segundo carro ligado do lado** (caro, mas você só pula para ele — RTO perto de zero).

---

## 💸 A lei fundamental: quanto menor, mais caro

Esta é a lição central, e o que a sua pós quer que você saiba decidir:

> **RTO e RPO menores custam exponencialmente mais caro.** Zerar os dois exige infra redundante completa, que pode custar o dobro ou mais.

```
Custo
  │                                      ╱ RTO/RPO = 0 (muito caro)
  │                                 ╱
  │                           ╱
  │                    ╱
  │           ╱
  │  ╱ RTO/RPO = dias (barato)
  └─────────────────────────────────────▶ exigência de recuperação
```

Por isso **não existe "quero RTO e RPO zero" de graça**. A decisão é de **negócio**, não só técnica: quanto custa para a empresa cada hora parada x quanto custa a infra para evitar isso. Um banco justifica gastar milhões em redundância; um blog pessoal, não.

**O papel do arquiteto** é fazer essa conta: entender o impacto de um desastre no negócio e dimensionar RTO/RPO (e o custo) proporcionalmente. Isso é literalmente o pilar de **Confiabilidade** do AWS Well-Architected.

---

## 🔗 Conceitos relacionados que caem junto

| Termo | O que é |
|---|---|
| **SLA** (Service Level Agreement) | O compromisso de disponibilidade com o cliente (ex.: 99,9% no ar). Ligado ao RTO |
| **Disaster Recovery (DR)** | O plano completo de recuperação de desastres. RTO/RPO são as metas dele |
| **Business Continuity** | Visão mais ampla: manter o negócio funcionando, não só a TI |
| **Failover** | O ato de a réplica assumir quando o principal cai |
| **Backup x Réplica** | Backup é uma cópia no tempo (para restaurar); réplica é uma cópia viva (para assumir). Você precisa dos dois |
| **"9's" de disponibilidade** | 99,9% = ~8,7h fora/ano; 99,99% = ~52min/ano; 99,999% = ~5min/ano |

> **Cuidado clássico:** backup **não é** a mesma coisa que réplica. Uma réplica viva te dá RTO baixo (assume rápido), mas se alguém der um `DROP TABLE`, o erro é **replicado na hora** para a réplica também. O backup (cópia no tempo) é o que te salva de erro humano e ransomware. Você precisa dos dois.

---

## 🛠️ Na prática (PostgreSQL e Node)

**Dimensionando para o seu sistema (SIG, por exemplo):**
- Pergunte ao negócio: "se o sistema cair, quanto tempo paramos de trabalhar sem prejuízo sério?" → isso vira o **RTO**.
- Pergunte: "se perdermos o trabalho das últimas X horas, é tolerável?" → isso vira o **RPO**.

**No PostgreSQL:**
- Backup lógico simples (RPO em horas/dias): `pg_dump` agendado.
- RPO em minutos: ative o **WAL archiving** para point-in-time recovery.
- RTO baixo: configure uma **réplica de leitura** (streaming replication) que pode ser promovida a principal.

**Na aplicação Node**, um detalhe que ajuda no failover: use um **health check** que o balanceador consulta para saber se a instância está viva, e desenhe a app para ser **stateless** (sem guardar estado na memória local), para que qualquer instância possa assumir.

```js
// endpoint de health check — o load balancer checa se a app está saudável
app.get('/health', async (req, res) => {
  try {
    await db.query('SELECT 1');           // o banco responde?
    await redis.ping();                   // o cache responde?
    res.status(200).json({ status: 'ok' });
  } catch (err) {
    res.status(503).json({ status: 'unhealthy' }); // tira do balanceamento
  }
});
```

Quando a instância falha o health check, o balanceador para de mandar tráfego para ela e redireciona para outra, reduzindo o RTO sem intervenção humana.

---

## 📚 Livros para leitura

| Livro | Por quê |
|---|---|
| **AWS Well-Architected Framework (pilar de Reliability)** | Gratuito, oficial. Trata RTO/RPO e as estratégias de DR (Backup & Restore, Pilot Light, Warm Standby, Multi-Site) exatamente como aqui |
| **Site Reliability Engineering** (Google, O'Reilly) | Gratuito online. A bíblia de confiabilidade: SLAs, SLOs, orçamento de erro, como o Google mantém sistemas no ar |
| **Designing Data-Intensive Applications** (Kleppmann) | Sua Trilha 4. Capítulos sobre replicação e tolerância a falhas sustentam o RPO |
| **Release It!** (Michael Nygard) | Clássico sobre projetar sistemas resilientes a falhas em produção |

O mais direto ao ponto é o **Well-Architected** da AWS (de graça e oficial). Para profundidade, o **SRE do Google**.

---

## 🧠 Perguntas para testar o entendimento

1. Com a analogia do trabalho no computador que travou, explique a diferença entre RTO e RPO.
2. Seu backup roda a cada 4 horas e o desastre acontece às 10h. Qual foi o seu RPO real nesse incidente?
3. Por que RTO e RPO perto de zero são tão caros? Quem decide o quanto investir?
4. Qual a diferença entre um **backup** e uma **réplica**, e por que você precisa dos dois?
5. Um cliente exige "RPO zero". O que isso obriga você a implementar no banco?
6. Como um **health check** na sua API Node ajuda a reduzir o RTO?
