<div align="center">

# 📋 Docsy

**Plataforma Inteligente de Gestão e Análise Fiscal**

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-green?style=for-the-badge&logo=spring)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?style=for-the-badge&logo=postgresql)](https://www.postgresql.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7-green?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)

*Transformando a guarda de documentos fiscais em uma ferramenta de conformidade, rastreabilidade e projeção fiscal*

[Funcionalidades](#-funcionalidades-principais) • [Stack Tecnológica](#️-stack-tecnológica) • [Instalação](#-instalação-e-configuração) • [Documentação](#-documentação)

</div>

---

## 🎯 Sobre o Projeto

O **Docsy** é uma plataforma inteligente de gestão e análise fiscal que atua como o hub central de controle de documentos fiscais (NFe, NFSe, CTe, etc.) para escritórios de contabilidade.

### Conceito Central

Transformar a simples guarda de documentos (estoque) em uma **Base de Dados Fiscal Analítica**, auxiliando contadores na:
- ✅ **Conformidade fiscal** - Validação e rastreabilidade completa
- ✅ **Tomada de decisão** - Análises e projeções fiscais
- ✅ **Preparação de obrigações acessórias** - Automação e organização
- ✅ **Rastreabilidade** - Conexão entre notas de entrada e saída
- ✅ **Projeção fiscal** - Agendamento e controle de notas recorrentes

---

## 🚀 Funcionalidades Principais

### 🔍 Finder - Controle e Rastreabilidade de Notas Fiscais

O Finder transforma o "estoque" em uma **Base de Dados Fiscal Analítica**.

#### 📤 Importação Inteligente
- **Upload de XML único** ou **ZIP com múltiplos arquivos**
- **Processamento automático** com classificação (Entrada/Saída/Serviço/Transporte)
- **Validação de schema** conforme SEFAZ
- **Extração completa de impostos**: ICMS, IPI, PIS, COFINS, ISS, IBS e CBS
- **Monitoramento de status** (Autorizada, Cancelada, Denegada)

#### 🔗 Rastreabilidade de Mercadorias
- **Vinculação Entrada-Saída** (manual ou automática)
- **Cálculo de CMV** (Custo da Mercadoria Vendida)
- **Apuração de créditos** ICMS/IPI a estornar/aproveitado
- **Histórico completo** por produto/SKU

#### 📊 Análise Fiscal Detalhada
- **Cálculos financeiros**: Lucro Bruto e Líquido por nota/período
- **Painel de Créditos/Débitos**: Resumo mensal de impostos
- **Filtros avançados**: CFOP, CST/CSOSN, Natureza da Operação, NCM
- **Dashboard analítico** com gráficos e métricas

### ⏰ Cronos - Controle e Projeção de Notas

Sistema de agendamento e controle de notas fiscais recorrentes.

#### 📅 Agendamento Recorrente
- **Templates de nota** configuráveis
- **Recorrência**: Mensal, Bimestral, Trimestral
- **Status de acompanhamento**: Pendente, Emitida, Atrasada

#### 📋 Tabela de Acompanhamento
- **Grid altamente configurável** com filtros poderosos
- **Visualização em calendário** para visão gerencial
- **Upload de comprovantes** (PDF/XML)

---

## 🛠️ Stack Tecnológica

### Frontend
- **Next.js 15** - Framework React com App Router
- **TypeScript 5.x** - Tipagem estática
- **TailwindCSS 4.x** - Estilização utilitária
- **Shadcn UI** - Componentes de interface
- **Magic UI** - Micro-interações e animações
- **TanStack Table v8** - Tabelas avançadas
- **Recharts** - Gráficos e visualizações
- **Framer Motion** - Animações

### Backend
- **Next.js API Routes** - API serverless
- **Spring Boot 4.0** - Framework Java (serviços específicos)
- **Supabase** - PostgreSQL + Autenticação
- **MongoDB Atlas** - Armazenamento de XMLs e PDFs
- **Redis (Upstash)** - Cache e filas
- **Bull** - Processamento assíncrono

### Infraestrutura
- **Vercel** - Deploy e hosting (Serverless)
- **Supabase** - Banco de dados gerenciado
- **MongoDB Atlas** - Banco NoSQL gerenciado
- **Upstash Redis** - Cache e filas gerenciadas
- **Sentry** - Monitoramento de erros
- **Vercel Analytics** - Analytics

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────┐
│   Frontend + Backend (Next.js 15)       │
│   App Router + API Routes               │
│   Deploy: Vercel (Serverless)           │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│   Queue Simples (Bull + Redis)           │
│   Processamento em background            │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│   Data Layer                             │
│   ┌──────────┐  ┌──────────┐           │
│   │Supabase  │  │ MongoDB  │           │
│   │(Postgres)│  │  Atlas   │           │
│   └──────────┘  └──────────┘           │
└──────────────────────────────────────────┘
```

### Decisões Arquiteturais

- **Monolito Modular** - Next.js Full-Stack para desenvolvimento rápido
- **Serviços Gerenciados** - Supabase, MongoDB Atlas, Upstash (menos infraestrutura)
- **Processamento Híbrido** - Síncrono para arquivo único, assíncrono para ZIP
- **Serverless** - Vercel para escalabilidade automática

---

## 📦 Instalação e Configuração

### Pré-requisitos

- **Node.js** 20.x ou superior
- **Java** 25 (para Spring Boot)
- **Maven** 3.9+ (para Spring Boot)
- **Git**

### 1. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/docsy.git
cd docsy
```

### 2. Instale as Dependências

#### Frontend (Next.js)
```bash
cd docsy
npm install
# ou
yarn install
# ou
pnpm install
```

#### Backend (Spring Boot)
```bash
cd docsy/docsy
mvn clean install
```

### 3. Configure as Variáveis de Ambiente

Crie um arquivo `.env.local` na raiz do projeto Next.js:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=sua_url_supabase
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua_chave_anon
SUPABASE_SERVICE_ROLE_KEY=sua_chave_service_role

# MongoDB
MONGODB_URI=sua_connection_string_mongodb

# Redis
REDIS_URL=sua_url_redis

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Para o Spring Boot, configure o `application.properties` ou use variáveis de ambiente:

```properties
# Perfil ativo (dev ou prod)
spring.profiles.active=dev

# PostgreSQL (Produção)
DATABASE_URL=jdbc:postgresql://localhost:5432/docsy
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=sua_senha

# MongoDB
MONGODB_URI=mongodb://localhost:27017/docsy_dev

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
```

### 4. Configure os Serviços

#### Supabase
1. Crie um projeto em [Supabase](https://supabase.com)
2. Configure a autenticação
3. Crie as tabelas necessárias (veja `docs/schemas.sql`)

#### MongoDB Atlas
1. Crie um cluster em [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Obtenha a connection string
3. Configure o acesso de rede

#### Redis (Upstash)
1. Crie uma database em [Upstash](https://upstash.com)
2. Obtenha a URL de conexão

### 5. Execute o Projeto

#### Frontend (Next.js)
```bash
npm run dev
# ou
yarn dev
# ou
pnpm dev
```

Acesse: [http://localhost:3000](http://localhost:3000)

#### Backend (Spring Boot)
```bash
cd docsy/docsy
mvn spring-boot:run
```

Acesse: [http://localhost:8080](http://localhost:8080)

---

## 🎨 Design System

### Paleta de Cores

- **Background**: `#f0f4ff`
- **Azul Puro**: `#0000FF`
- **Azul Turquesa**: `#219B9D`
- **Azul Escuro**: `#1a237e`
- **Azul Material**: `#1976d2`
- **Azul Claro**: `#81d4fa`

### Tipografia

- **Fonte Principal**: `'Lato', sans-serif`

### Temas

- ✅ Modo Light
- ✅ Modo Dark (suporte completo)

---

## 📚 Documentação

### Documentos Principais

- **[DOCSY-CORE.md](./docs/DOCSY-CORE.md)** - Documentação completa do projeto
- **[CLAUDE.md](./docs/CLAUDE.md)** - Plano de desenvolvimento otimizado (1 mês)
- **[DOCSY-PLANO.md](./docs/DOCSY-PLANO.md)** - Plano detalhado de desenvolvimento

### Estrutura do Projeto

```
docsy/
├── docsy/                    # Backend Spring Boot
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/docsy/docsy/
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       ├── application-dev.properties
│   │   │       └── application-prod.properties
│   │   └── test/
│   └── pom.xml
├── src/                      # Frontend Next.js
│   ├── app/                  # App Router
│   ├── components/           # Componentes React
│   ├── lib/                  # Utilitários
│   └── types/                # Tipos TypeScript
├── docs/                     # Documentação
│   ├── DOCSY-CORE.md
│   ├── CLAUDE.md
│   └── DOCSY-PLANO.md
├── .env.local               # Variáveis de ambiente (não versionado)
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🚀 Deploy

### Vercel (Recomendado)

```bash
# Instale a CLI do Vercel
npm i -g vercel

# Faça o deploy
vercel
```

### Variáveis de Ambiente no Vercel

Configure todas as variáveis de ambiente no painel do Vercel:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `MONGODB_URI`
- `REDIS_URL`
- `NEXT_PUBLIC_APP_URL`

### Spring Boot (Produção)

Para produção, use o perfil `prod`:

```bash
mvn clean package
java -jar target/docsy-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

---

## 🧪 Desenvolvimento

### Scripts Disponíveis

#### Next.js
```bash
npm run dev          # Desenvolvimento
npm run build        # Build de produção
npm run start        # Iniciar produção
npm run lint         # Linter
```

#### Spring Boot
```bash
mvn spring-boot:run  # Executar aplicação
mvn test             # Executar testes
mvn clean package    # Build
```

### Perfis do Spring Boot

- **dev** - Desenvolvimento com H2 (banco em memória)
- **prod** - Produção com PostgreSQL

Para usar um perfil específico:

```bash
# Desenvolvimento
mvn spring-boot:run -Dspring-boot.run.profiles=dev

# Produção
mvn spring-boot:run -Dspring-boot.run.profiles=prod
```

### Estrutura de Desenvolvimento

O projeto segue uma arquitetura modular:

- **Frontend**: Next.js 15 com App Router
- **Backend API**: Next.js API Routes
- **Backend Services**: Spring Boot (quando necessário)
- **Banco de Dados**: Supabase (PostgreSQL) + MongoDB Atlas
- **Cache/Filas**: Redis (Upstash)

---

## ⚖️ Conformidade Legal e Fiscal

O Docsy garante **total aderência à legislação brasileira vigente**, incluindo:

- ✅ **Obrigações fiscais, tributárias e contábeis** (federal, estadual e municipal)
- ✅ **Preparação para Reforma Tributária** (IVA Dual)
- ✅ **LGPD** - Legislação de proteção de dados
- ✅ **Normas de defesa do consumidor**
- ✅ **Leis trabalhistas**

### Capacidades

1. **Cálculo e Controle** - Todos os documentos fiscais eletrônicos
2. **Cálculo de Impostos** - ICMS, IPI, PIS, COFINS, ISS e futuros impostos
3. **Auditoria e Rastreabilidade** - Registro completo e rastreável
4. **Atualizações Automáticas** - Mecanismo para atualizações regulatórias

---

## 🔒 Segurança

### Implementações de Segurança

1. **Autenticação e Autorização**
   - OAuth 2.0 / OpenID Connect
   - Autenticação Multifator (MFA)
   - Refresh token automático

2. **Proteção de Dados**
   - Criptografia em trânsito (SSL/TLS)
   - Criptografia em repouso
   - Validação e sanitização de entrada

3. **Auditoria e Monitoramento**
   - Logs de segurança detalhados
   - Rastreamento de atividades
   - Monitoramento com Sentry

---

## 📊 Roadmap

### Fase 1: Fundação (Semana 1)
- ✅ Setup e infraestrutura
- ✅ Design system completo
- ✅ Autenticação completa

### Fase 2: Finder Core (Semana 2)
- ✅ Upload XML/ZIP
- ✅ Processamento e extração de impostos
- ✅ Classificação automática

### Fase 3: Finder Avançado (Semana 3)
- ✅ Tabela avançada com filtros
- ✅ Dashboard analítico
- ✅ Visualização de detalhes

### Fase 4: Features Avançadas (Semana 4)
- ✅ Rastreabilidade manual
- ✅ Cronos (agendamento)
- ✅ Exportação Excel/PDF
- ✅ Deploy em produção

### Próximas Fases
- 🔄 Processamento assíncrono avançado (Kafka)
- 🔄 Rastreabilidade automática com IA
- 🔄 Relatórios personalizáveis
- 🔄 Integração SEFAZ completa

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Faça um Fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### Padrões de Código

- **TypeScript** - Tipagem estrita
- **ESLint + Prettier** - Formatação consistente
- **Conventional Commits** - Mensagens de commit padronizadas
- **Testes** - Cobertura para funcionalidades críticas

---

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👥 Autores

- **Seu Nome** - *Desenvolvimento Inicial* - [SeuGitHub](https://github.com/seu-usuario)

---

## 🙏 Agradecimentos

- [Next.js](https://nextjs.org/) - Framework React
- [Supabase](https://supabase.com/) - Backend como serviço
- [Shadcn UI](https://ui.shadcn.com/) - Componentes de interface
- [Vercel](https://vercel.com/) - Deploy e hosting

---

<div align="center">

**Desenvolvido com ❤️ para escritórios de contabilidade**

[⬆ Voltar ao topo](#-docsy)

</div>
