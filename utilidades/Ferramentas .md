# 🚀 DevOps Toolbox: o arsenal do CI/CD

Este é um guia rápido com as ferramentas mais usadas em cada etapa de uma pipeline de CI/CD, do commit até o monitoramento em produção.

> Pense na pipeline como uma linha de montagem: cada ferramenta é uma estação que pega o trabalho da anterior, faz a sua parte e passa adiante.

---

## 📑 Sumário

1. [Orquestradores de CI/CD](#1-%EF%B8%8F-orquestradores-de-cicd)
2. [Controladores de versão](#2--controladores-de-versão)
3. [Ferramentas de build](#3--ferramentas-de-build)
4. [Frameworks de testes](#4--frameworks-de-testes)
5. [Análise de qualidade](#5--análise-de-qualidade)
6. [Análise de segurança](#6--análise-de-segurança)
7. [Containerização, deploy e registro](#7--containerização-deploy-e-registro)
8. [Infraestrutura como código (IaC)](#8--infraestrutura-como-código-iac)
9. [Monitoramento, observabilidade e logs](#9--monitoramento-observabilidade-e-logs)

---

## 1. ⚙️ Orquestradores de CI/CD

Executam a pipeline e coordenam todas as etapas.

- Jenkins
- GitHub Actions
- GitLab CI/CD
- Azure DevOps Pipelines
- CircleCI

## 2. 🌿 Controladores de versão

Guardam o histórico do código e disparam a pipeline.

- Git
- SVN

## 3. 🔨 Ferramentas de build

Compilam, empacotam e resolvem dependências.

- Maven
- Gradle
- npm
- Yarn
- pnpm
- MSBuild
- dotnet CLI
- setuptools
- Poetry

## 4. 🧪 Frameworks de testes

Verificam se o código faz o que deveria.

- JUnit
- TestNG
- Jest
- Mocha
- pytest
- xUnit

## 5. 📊 Análise de qualidade

Medem a saúde do código: duplicação, complexidade, code smells.

- SonarQube
- Code Climate
- Codacy

## 6. 🔒 Análise de segurança

Procuram vulnerabilidades no código, nas dependências e nas imagens.

- SonarQube Security
- Fortify
- OWASP Dependency-Check
- Snyk
- Trivy
- Anchore
- Clair

## 7. 🐳 Containerização, deploy e registro

Empacotam a aplicação, publicam as imagens e sobem os ambientes.

- Docker
- Docker Swarm
- Kubernetes
- Docker Hub
- GitHub Container Registry
- ACR (Azure Container Registry)

## 8. 🏗️ Infraestrutura como código (IaC)

Descrevem e criam a infraestrutura em arquivos versionados.

- Terraform
- Ansible
- Pulumi
- CloudFormation

## 9. 📡 Monitoramento, observabilidade e logs

Acompanham a pipeline e a aplicação em produção.

- Jenkins UI
- GitLab Pipeline UI
- Azure DevOps Pipeline Monitor
- Grafana
- ELK (Elasticsearch, Logstash, Kibana)
- Datadog
- New Relic

---

## 🔄 Fluxo resumido

```
Commit (Git) → Orquestrador → Build → Testes → Qualidade → Segurança
    → Container/Registro → Deploy (IaC + Kubernetes) → Monitoramento
```
