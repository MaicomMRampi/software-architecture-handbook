# ☁️ AWS Elastic Beanstalk

> Suba uma aplicação na AWS sem precisar configurar servidor, load balancer, auto scaling e deploy na mão. A AWS monta tudo por você.

**Trilha 4: Cloud, Integração e Segurança** · Referência: *Cloud Computing: Concepts, Technology & Architecture* (Thomas Erl)

---

## 📌 Sumário

- [O que é, em uma frase](#-o-que-é-em-uma-frase)
- [A analogia](#-a-analogia-o-restaurante)
- [Onde ele se encaixa (IaaS, PaaS, SaaS)](#-onde-ele-se-encaixa-iaas-paas-saas)
- [O que ele cria por baixo](#-o-que-ele-cria-por-baixo)
- [Conceitos centrais](#-conceitos-centrais)
- [Como funciona um deploy](#-como-funciona-um-deploy)
- [Estratégias de deploy](#-estratégias-de-deploy)
- [Deploy de uma app Node.js, passo a passo](#-deploy-de-uma-app-nodejs-passo-a-passo)
- [Configuração com .ebextensions](#-configuração-avançada-ebextensions)
- [Beanstalk x alternativas](#-beanstalk-x-alternativas)
- [Vantagens e limitações](#-vantagens-e-limitações)
- [Leituras](#-leituras)

---

## 🎯 O que é, em uma frase

O Elastic Beanstalk é um serviço **PaaS** da AWS que **recebe o seu código** e, sozinho, provisiona e gerencia toda a infraestrutura para rodá-lo: servidores, balanceador de carga, escalonamento automático, monitoramento e deploy. Você cuida da aplicação; ele cuida do resto.

Ponto importante: **o Beanstalk não cobra nada a mais**. Você paga só pelos recursos que ele cria por baixo (as instâncias EC2, o load balancer etc.). É um "orquestrador" grátis desses serviços.

---

## 🍽️ A analogia: o restaurante

Imagine que você quer servir um prato (a sua aplicação) para os clientes (os usuários).

- **Fazer tudo sozinho (IaaS puro, EC2 na mão):** você aluga um galpão vazio, compra fogão, contrata garçons, monta a cozinha, cuida da louça. Controle total, mas muito trabalho.
- **Elastic Beanstalk (PaaS):** você chega num restaurante **já montado e equipado**, entrega a sua **receita** (o código), e a estrutura toda (cozinha, garçons, mais garçons quando lota) **já existe e se ajusta sozinha**. Você só se preocupa com o prato.
- **Delivery pronto (SaaS):** você nem cozinha; só pede a comida pronta.

O Beanstalk é o **restaurante equipado**: você entrega a receita e ele serve, contrata mais garçom quando enche e lava a louça.

---

## 🧱 Onde ele se encaixa (IaaS, PaaS, SaaS)

Este é o conceito-raiz da Trilha 4. Os três modelos de nuvem se diferenciam por **quanto você gerencia x quanto a AWS gerencia**:

```
        VOCÊ GERENCIA                          AWS GERENCIA
IaaS  │ app, runtime, SO, escala      │ hardware, rede             │  (EC2)
PaaS  │ app                           │ runtime, SO, escala, rede  │  (Elastic Beanstalk)
SaaS  │ nada (só usa)                 │ tudo                       │  (Gmail, Salesforce)
```

| Modelo | O que é | Você cuida de | Exemplo AWS |
|---|---|---|---|
| **IaaS** | Infraestrutura como serviço | SO, runtime, deploy, escala | EC2, VPC |
| **PaaS** | Plataforma como serviço | Só o código | **Elastic Beanstalk** |
| **SaaS** | Software como serviço | Nada, só usa | WorkMail |

O Beanstalk é o exemplo clássico de **PaaS**: você entrega o código e ele cuida da plataforma. Mas com um diferencial que já veremos: ele te deixa **espiar e mexer** na infraestrutura embaixo, coisa que um PaaS "fechado" não permite.

---

## ⚙️ O que ele cria por baixo

Quando você faz um deploy, o Beanstalk provisiona automaticamente (num ambiente de produção típico):

```
            Internet
               │
               ▼
     ┌───────────────────┐
     │  Load Balancer    │  distribui o tráfego (ELB)
     │  (termina o TLS)  │
     └─────────┬─────────┘
               │
     ┌─────────┴─────────┐
     │   Auto Scaling    │  cria/remove instâncias conforme a carga
     │  ┌─────┐ ┌─────┐  │
     │  │ EC2 │ │ EC2 │  │  suas instâncias rodando o app
     │  └─────┘ └─────┘  │
     └───────────────────┘
               │
        CloudWatch  (métricas, logs, alarmes)
        S3          (guarda as versões do seu código)
```

Repare: load balancer, auto scaling, EC2, CloudWatch, S3. Montar tudo isso na mão levaria horas e exigiria conhecimento de cada serviço. O Beanstalk faz em minutos, a partir de um `.zip` do seu código.

---

## 🧩 Conceitos centrais

Quatro termos que você precisa dominar (e que caem em prova de certificação AWS):

| Termo | O que é | Analogia |
|---|---|---|
| **Application** | O container lógico do seu projeto. Agrupa tudo | O restaurante inteiro |
| **Application Version** | Uma versão específica do seu código (um `.zip` rotulado), guardada no S3 | Uma edição da receita |
| **Environment** | Uma infraestrutura rodando **uma versão** do código. Você pode ter vários (dev, staging, prod) | Uma unidade do restaurante funcionando |
| **Platform** | A combinação de SO + runtime + servidor web que roda o app (ex.: Node.js sobre Amazon Linux 2023 com Nginx) | A cozinha equipada para um tipo de prato |

**Dois tipos de environment:**
- **Web server environment:** responde a requisições HTTP. É o comum (uma API, um site).
- **Worker environment:** processa tarefas em segundo plano, lendo de uma fila (SQS). Para trabalhos pesados que não podem travar a resposta ao usuário.

> Essa separação web/worker é a mesma ideia de quando você tira um processamento pesado da requisição e joga numa fila (como faria com o RabbitMQ no NestJS). Aqui a AWS já te entrega o worker pronto, ligado a uma fila SQS.

**Sobre a Platform (atualização importante):** as plataformas rodam hoje sobre o **Amazon Linux 2023**. As versões antigas (Amazon Linux AMI e Amazon Linux 2) foram **aposentadas** (AL1 em 2022, AL2 em 2026). Na prática: ao criar um ambiente, escolha sempre a branch mais recente da plataforma Node.js, e mantenha atualizado, porque branches antigas são descontinuadas com o tempo.

---

## 🔄 Como funciona um deploy

```
1. Você empacota o código        →  app.zip
2. Envia (eb deploy ou console)  →  Beanstalk
3. Beanstalk guarda a versão     →  S3
4. Provisiona/atualiza o ambiente →  EC2, LB, Auto Scaling
5. Instala dependências e sobe    →  npm install, npm start
6. Health check                   →  o ambiente fica "Green" (saudável)
```

O Beanstalk monitora a **saúde** do ambiente e mostra um status por cor: **Green** (ok), **Yellow** (atenção), **Red** (problema). Isso aparece no console e no CloudWatch.

---

## 🚀 Estratégias de deploy

Quando você sobe uma versão nova, como substituir a antiga sem derrubar o site? O Beanstalk oferece opções, e isso é **decisão de arquitetura** (trade-off entre custo, velocidade e risco):

| Estratégia | Como funciona | Downtime? | Custo extra |
|---|---|---|---|
| **All at once** | Atualiza todas as instâncias de uma vez | Sim (segundos) | Nenhum |
| **Rolling** | Atualiza em lotes | Não, mas capacidade reduzida | Nenhum |
| **Rolling with additional batch** | Cria instâncias extras antes de atualizar | Não, capacidade mantida | Pequeno |
| **Immutable** | Sobe um conjunto novo e completo, depois troca | Não, mais seguro | Maior |
| **Blue/Green** | Ambiente novo em paralelo, troca a URL (CNAME swap) no fim | Não, reversão instantânea | Dobro temporário |

**Analogia:** trocar os pneus do carro. *All at once* é parar e trocar os quatro (o carro para). *Rolling* é trocar um de cada vez (anda mancando). *Blue/Green* é ter um segundo carro pronto e só pular para ele.

Para produção, **Rolling with additional batch** ou **Immutable** são os mais seguros. Para dev, **All at once** (rápido e grátis).

---

## 🟢 Deploy de uma app Node.js, passo a passo

A sua stack (Node) é uma das plataformas suportadas. O fluxo com a **EB CLI**:

**1. Instale a CLI e inicialize o projeto**
```bash
pip install awsebcli
eb init
# escolha: região, aplicação, plataforma (Node.js)
```

**2. Prepare a aplicação**
O Beanstalk procura, por padrão, um `npm start` no seu `package.json`:
```json
{
  "scripts": { "start": "node dist/main.js" }
}
```
E a app deve escutar na porta que o Beanstalk injeta via variável de ambiente:
```js
const port = process.env.PORT || 8080;
app.listen(port);
```

**3. Crie o ambiente e suba**
```bash
eb create meu-ambiente-prod   # cria toda a infra (primeira vez)
eb deploy                     # envia novas versões depois
eb open                       # abre a URL no navegador
```

**4. Configure variáveis de ambiente** (sua string do PostgreSQL, por exemplo)
```bash
eb setenv DATABASE_URL=postgres://... NODE_ENV=production
```

Pronto: a sua API fica no ar com URL pública, HTTPS no load balancer, auto scaling e logs, sem você tocar numa instância EC2.

> **Cuidado com build:** para NestJS/TypeScript, garanta que o `tsc` rodou (a pasta `dist` existe) ou configure o build no deploy. Um erro comum é subir só o `.ts` e o `npm start` não achar o `dist`.

---

## 🔧 Configuração avançada: .ebextensions

Para ajustes finos (comandos no deploy, pacotes do SO, variáveis), você cria uma pasta `.ebextensions/` com arquivos `.config` (YAML) no projeto:

```yaml
# .ebextensions/01-node.config
option_settings:
  aws:elasticbeanstalk:application:environment:
    NODE_ENV: production
  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 6
```

Isso é o que diferencia o Beanstalk de um PaaS fechado: você **pode descer** ao detalhe da infra quando precisa, sem perder a praticidade.

---

## 🆚 Beanstalk x alternativas

A AWS tem várias formas de rodar uma aplicação. Saber escolher é o papel do arquiteto:

| Serviço | O que é | Quando usar |
|---|---|---|
| **EC2** (IaaS) | Servidor cru | Controle total, configuração específica |
| **Elastic Beanstalk** (PaaS) | Orquestra EC2 + LB + scaling por você | App web/API tradicional, quer praticidade **com** acesso à infra |
| **App Runner** | Mais novo e simples: do código/container ao HTTPS, zero config | API ou microsserviço containerizado, deploy rapidíssimo, não quer nem ver a infra |
| **ECS / Fargate** | Orquestração de containers | Microsserviços, controle de containers sem gerenciar servidor (Fargate) |
| **Lambda** (Serverless) | Função que roda sob demanda | Eventos, picos, cobrança por execução |

**Resumo da escolha:**
- Quer o caminho **mais simples** para uma app containerizada → **App Runner**.
- Quer praticidade **mas** com acesso para ajustar a infra → **Elastic Beanstalk**.
- Quer **controle total** → EC2 ou ECS.
- Carga **esporádica/orientada a eventos** → Lambda.

O Beanstalk é um ótimo meio-termo: mais fácil que EC2, mais flexível que App Runner.

---

## ✅ Vantagens e limitações

**Vantagens:**
- Deploy rápido, sem configurar infra na mão.
- De graça (paga só os recursos).
- Auto scaling, load balancing e health check prontos.
- Dá para **descer ao detalhe** da infra (`.ebextensions`, acesso às EC2).
- Suporta várias linguagens e também **Docker**.

**Limitações:**
- Menos controle que EC2/ECS para arquiteturas muito específicas.
- A "mágica" esconde complexidade: quando algo quebra fundo na infra, você precisa entender EC2, LB e Auto Scaling para depurar.
- Para microsserviços modernos em container, ECS/Fargate ou App Runner costumam ser mais indicados.
- As plataformas têm ciclo de vida: branches antigas são aposentadas e exigem migração.

---

## 📚 Leituras

- **Thomas Erl, *Cloud Computing*** — capítulos sobre modelos de entrega (IaaS, PaaS, SaaS) e mecanismos de nuvem. É a base conceitual deste tema.
- Documentação oficial: [AWS Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)
- Comparação oficial: [App Runner x Elastic Beanstalk](https://aws.amazon.com/compare/app-runner-and-elastic-beanstalk/)

> ⚠️ **Dados que mudam:** versões de plataforma, datas de aposentadoria e detalhes de preço mudam com frequência. Para qualquer informação de versão ou custo em trabalho da pós, confirme na documentação oficial da AWS na data.

---

## 🧠 Perguntas para testar o entendimento

1. Por que o Elastic Beanstalk é **PaaS** e não IaaS, se ele usa EC2 por baixo?
2. Qual a diferença entre uma **Application**, uma **Application Version** e um **Environment**?
3. Você precisa atualizar uma API em produção **sem downtime e podendo reverter na hora**. Qual estratégia de deploy escolhe, e qual o custo dela?
4. Quando você preferiria **App Runner** em vez de Elastic Beanstalk?
5. Sua app Node sobe mas fica **Red** (não saudável). Cite dois lugares onde você investigaria.
