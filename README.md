# 🚀 MeuSistema API — Backend Cloud Native (Java 17 + Spring Boot 3)

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=fff)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=springboot&logoColor=fff)
![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonaws&logoColor=fff)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=fff)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RDS-4169E1?logo=postgresql&logoColor=fff)

Este repositório contém a implementação de uma API Backend completa (desenvolvida através do curso da Programaai.dev[https://programaai.dev/]), migrada de um ambiente local para uma arquitetura **Cloud Native**. Durante o desenvolvimento, apliquei conceitos de **infraestrutura como código**, **esteiras de CI/CD**, **containerização** e **segurança stateless**.

O objetivo final foi alcançado: sair do "funciona na minha máquina" para uma solução **escalável, resiliente e segura na nuvem**.

---

## 🏗️ O que construímos:

Neste projeto, não apenas codifiquei a API, mas também projetei e automatizei todo o seu ecossistema na AWS:

1.  **Infraestrutura Automatizada (IaC):** Utilizei **Terraform** para provisionar toda a infraestrutura de rede (VPC, Subnets, Security Groups) e o banco de dados **RDS PostgreSQL** em subnets privadas, garantindo que o banco não seja acessível pela internet pública.
2.  **Containerização com Docker:** Criei o `Dockerfile` otimizado para a aplicação Spring Boot, garantindo portabilidade entre ambientes.
3.  **Pipeline de Deploy (CI/CD):** Configurei **GitHub Actions** para automatizar o ciclo de vida da aplicação. Ao realizar um push na branch `main`:
    - O JAR é gerado via Maven.
    - Uma nova imagem Docker é buildada e enviada para o **Amazon ECR**.
    - O **AWS App Runner** é atualizado automaticamente com a nova versão.
4.  **Segurança e Autenticação:** Implementei **Spring Security** com **JWT (JSON Web Token)** de forma totalmente *stateless*, permitindo que a aplicação escale horizontalmente sem perda de contexto de sessão.

---

## 🗺️ O Mapa da Nuvem (Arquitetura AWS)

### 1) Caminho de execução (runtime)
```mermaid
graph LR
  U["Usuário (Browser)"] --> V["Vercel (Frontend)"]
  V --> I["Internet (HTTPS)"]
  I --> AR["AWS App Runner (Spring Boot)"]
  AR --> RDS["Amazon RDS (PostgreSQL)"]
```

### 2) Esteira de Entrega (CI/CD)
```mermaid
graph LR
  GH["GitHub (push na main)"] --> GA["GitHub Actions (build)"]
  GA --> DOCKER["Docker build (imagem)"]
  DOCKER --> ECR["Amazon ECR (registry)"]
  ECR --> AR["AWS App Runner (deploy)"]
```

---

## 🧠 Deep Dive no Código (Destaques Técnicos)

### 1) 🔐 Segurança: JWT Stateless & CORS
A aplicação utiliza o padrão **Stateless** para máxima escalabilidade. Cada requisição é autenticada via header `Authorization: Bearer <token>`. Configurei também políticas de **CORS** para permitir chamadas seguras vindo apenas dos meus domínios confiáveis na Vercel e ambientes de desenvolvimento.

### 2) 🧱 Padrão DTO e Mapeamento
Utilizei o padrão **DTO (Data Transfer Object)** com **MapStruct** para garantir o desacoplamento total entre as entidades do banco de dados e o contrato da API (JSON). Isso protege a lógica interna de alterações externas e melhora a performance.

### 3) 🧯 Tratamento Global de Exceções
Implementei um `GlobalExceptionHandler` usando `@ControllerAdvice`. Isso garante que qualquer erro na aplicação (como `ResourceNotFound` ou erros de validação) retorne um JSON padronizado e amigável para o frontend, facilitando o debug e a experiência do usuário.

---

## 🚦 Como rodar este projeto?

### Pré-requisitos:
- Docker instalado.
- Conta AWS configurada (Access Key/Secret).
- Terraform instalado localmente.

### Passos:
1.  **Infraestrutura:** Acesse a pasta `infra/` e execute `terraform init`, `plan` e `apply`.
2.  **Variáveis de Ambiente:** Configure os Secrets no GitHub (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `TF_DB_USER`, `TF_DB_PASSWORD`).
3.  **Deploy:** Faça um push para a branch `main` e acompanhe o deploy na aba **Actions**.

---

## 💸 Gestão de Custos
Para evitar cobranças desnecessárias após os testes, a infraestrutura pode ser completamente removida com um único comando:
```bash
cd infra/
terraform destroy
```

---
*Projeto desenvolvido como parte do programa de formação em Backend Cloud Native.*
