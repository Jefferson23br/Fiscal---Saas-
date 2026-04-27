# Fiscal SaaS

SaaS fiscal focado em **importacao de XML (NF-e e NFS-e)**, controle de **creditos e debitos por imposto**, seguranca por empresa e base pronta para evolucao de obrigacoes como **SPED Fiscal**.

> Objetivo do produto: reduzir trabalho manual fiscal, aumentar rastreabilidade das apuracoes e dar clareza operacional para times contabil/fiscal.

---

## Stack Tecnologica

### Visao Visual das Stacks

<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,typescript,express,prisma,postgres,redis,nextjs,react,css,docker,nginx&perline=6" alt="Stacks principais do projeto" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PM2-2B037A?logo=pm2&logoColor=white" alt="PM2" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare" />
</p>

### Backend
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)

### Frontend
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![CSS Modules](https://img.shields.io/badge/CSS_Modules-1572B6?logo=css3&logoColor=white)

### Infra e Deploy
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-2B037A?logo=pm2&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)

---

## Visao do Projeto

Este projeto foi desenhado como uma plataforma fiscal SaaS multiempresa, com foco em:

- ingestao de documentos fiscais XML com regras de negocio reais;
- segregacao de acesso por usuario e empresa;
- apuracao tributaria rastreavel;
- gestao de creditos parcelados (ex.: 1/48 para ICMS/PIS/COFINS);
- base confiavel para evolucao de relatorios e integracoes obrigatorias.

---

## Principais Funcionalidades

- **Importacao XML**: suporte a NF-e e NFS-e, com tratamento de layouts distintos.
- **Deteccao de direcao**: classificacao automatica de ENTRADA/SAIDA.
- **Controle de regime tributario**: Simples/MEI, Lucro Real e Lucro Presumido.
- **Regra de credito por nota**: automatico, apenas PIS/COFINS ou sem credito.
- **Escopo por empresa**: usuario enxerga somente empresas autorizadas.
- **Convites de acesso**: compartilhamento seguro entre usuarios.
- **Painel fiscal**: resumo por imposto, documentos processados e filtros por periodo.
- **Credito parcelado por nota**: selecao de impostos especificos por documento.
- **Saldo universal acumulado**: visao do credito disponivel ate a data de corte.
- **Rastreabilidade**: trilha de auditoria para eventos criticos (ex.: parcelamentos).
- **Exportacoes**: CSV, XLSX e ZIP com XMLs do periodo.

---

## Arquitetura (Monorepo)

```txt
Fiscal/
  apps/
    backend/   -> API REST, autenticacao, parser XML, regras fiscais, exportacoes
    frontend/  -> Dashboard fiscal (Next.js)
  docker-compose.yml -> Postgres + Redis para ambiente local
```

---

## Seguranca e Governanca

- autenticacao com JWT em cookie HttpOnly;
- autorizacao por vinculo usuario-empresa;
- bloqueio de importacao de XML sem permissao da empresa;
- auditoria de eventos de importacao e parcelamento;
- isolamento de dados por tenant/company.

---

## Como Rodar Localmente

### 1) Subir dependencias de infraestrutura

```bash
docker compose up -d
```

### 2) Instalar dependencias

```bash
npm install
```

### 3) Configurar ambiente

- copiar `apps/backend/.env.example` para `apps/backend/.env`
- ajustar credenciais de banco, CORS e autenticacao

### 4) Preparar banco

```bash
npm run prisma:generate -w apps/backend
npm run prisma:migrate -w apps/backend
```

> Em cenarios sem migrations versionadas, pode ser usado `npx prisma db push` no backend.

### 5) Executar backend

```bash
npm run dev -w apps/backend
```

### 6) Executar frontend

```bash
npm run dev -w apps/frontend
```

---

## Build para Producao

```bash
npm run build -w apps/backend
npm run build -w apps/frontend
```

Backend (PM2):

```bash
pm2 start "node dist/src/server.js" --name fiscal-backend
pm2 save
```

---

## Diferenciais Tecnicos (visao recrutador)

- dominio fiscal aplicado com regras de credito/debito e cenarios reais de operacao;
- foco em produto SaaS multiempresa com seguranca de acesso;
- estrutura escalavel para evolucao de compliance (SPED);
- experiencia fullstack ponta a ponta: parsing, regras, API, dashboard e deploy.

---

## Andamento do Projeto (Status)

### Escopo ja implementado

- **Base SaaS multiempresa**
  - autenticacao com login/sessao;
  - autorizacao por vinculo usuario-empresa;
  - convites de acesso para compartilhamento seguro.
- **Motor fiscal de importacao**
  - suporte a NF-e e NFS-e;
  - deteccao de ENTRADA/SAIDA;
  - persistencia de XML bruto em armazenamento organizado por periodo.
- **Regras tributarias aplicadas**
  - regime tributario na importacao (Simples/MEI, Lucro Real, Lucro Presumido);
  - controle de creditamento por nota (automatico, apenas PIS/COFINS, sem credito).
- **Apuracao e visao operacional**
  - resumo tributario por imposto;
  - filtros por competencia e por intervalo de datas;
  - exportacoes CSV, XLSX e ZIP de XMLs.
- **Gestao de creditos parcelados**
  - parcelamento por nota lancada;
  - selecao individual de impostos por nota (ICMS, PIS, COFINS etc.);
  - apropriacao em N parcelas (ex.: 1/48) com impacto no historico mensal.
- **Controle de saldo acumulado**
  - painel de saldo universal acumulado ate a data de corte;
  - visao por imposto e consolidado total.
- **Auditoria funcional**
  - rastreio de parcelamentos com origem da nota e eventos de trilha.

### Escopo em evolucao (proxima fase)

- **Camada de compliance SPED**
  - estruturacao especifica para Bloco G e demais blocos relevantes;
  - validacoes de consistencia antes da geracao oficial.
- **Observabilidade e operacao**
  - trilha de auditoria com tela dedicada e filtros por evento;
  - indicadores de qualidade de dados e acompanhamento de processos fiscais.
- **Fila assincrona de producao**
  - processamento de importacao com retries, estado por lote e maior resiliencia.

### Pendencias prioritarias

- implementar relatorios orientados a obrigacoes acessorias (SPED);
- ampliar cobertura de testes automatizados (parser, regras fiscais e autorizacao);
- refinamento de UX com separacao visual adicional por contexto operacional;
- documentacao de casos fiscais avancados (creditos extemporaneos, ajustes e estornos).

### Resumo executivo do andamento

Projeto encontra-se em **estagio funcional avancado (MVP+ consolidado)**, com operacao fiscal ponta a ponta, controle de creditos parcelados e base multiempresa segura.  
O proximo ciclo concentra-se em **compliance SPED, robustez operacional e governanca de dados** para maturidade de producao.

## Roadmap Curto Prazo

- trilha de auditoria filtravel por periodo/evento na UI;
- relatorios focados em SPED (inclusive blocos de controle de credito);
- melhoria da fila assincrona de importacao com retries e observabilidade;
- suite de testes automatizados para parser e regras fiscais.

- ---

Para acesso ao codigo solicite via Email: Jeffersonlima@jeffersonlima.net.br 

Acesso https://mediumspringgreen-rail-800013.hostingersite.com/login/
