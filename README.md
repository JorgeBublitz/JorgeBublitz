![Jorge Bublitz — Backend Developer](https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0b5ed7,100:059669&height=180&section=header&text=Jorge%20Bublitz&fontSize=64&fontColor=ffffff&desc=Backend%20Developer%20%E2%80%A2%20Node.js%20%7C%20TypeScript%20%7C%20Python&descAlignY=72&animation=fadeIn)

[![Projeto Principal-Matrify Showcase](https://img.shields.io/badge/Projeto%20Principal-Matrify%20Showcase-059669?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JorgeBublitz/Matrify-Showcase)
[![App ao Vivo-tcc-matrify.vercel.app](https://img.shields.io/badge/App%20ao%20Vivo-tcc--matrify.vercel.app-0b5ed7?style=for-the-badge&logo=vercel&logoColor=white)](https://tcc-matrify.vercel.app)
[![LinkedIn-jorgebublitz6](https://img.shields.io/badge/LinkedIn-jorgebublitz6-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jorgebublitz6/)

> Graduando em Ciência da Computação na UNIPÊ (2023–2027, conclusão prevista para julho de 2027), João Pessoa/PB.

> Desenvolvedor Back-end (**Node.js/TypeScript** e **Python/FastAPI**) · Em busca de oportunidade como desenvolvedor backend júnior ou estagiário — presencial em João Pessoa ou remoto · Inglês básico (leitura técnica com apoio de ferramentas).

> Projeto principal: **[Matrify](https://github.com/JorgeBublitz/Matrify-Showcase)** — plataforma de planejamento de roadmaps por capacidade, em produção na **v4.0.5**.

## 👋 Sobre Mim

<img align="right" src="assets/profile-hero.gif" width="260" alt="Luffy Gear 5" />

Olá! Sou o **Jorge Bublitz**, graduando em **Ciência da Computação no UNIPÊ** (João Pessoa, PB) e desenvolvedor **Backend & Full-Stack** focado em **Node.js, TypeScript e Python**.

Projeto e evoluo sistemas com foco em **consistência de dados, concorrência e resiliência**: APIs REST em camadas (**Fastify/Express, Prisma, PostgreSQL e MongoDB**), coordenação distribuída (**Redis Lua, RabbitMQ, Transactional Outbox/Inbox**), segurança (**JWT com hash SHA-256, rotação atômica e PostgreSQL RLS**) e pipelines de **CI/CD com Docker e GitHub Actions** (11 repositórios públicos com CI).

No TCC, desenvolvi em equipe o **[Matrify](https://github.com/JorgeBublitz/Matrify-Showcase)** — uma plataforma de planejamento de roadmaps por capacidade baseada na **Matriz Bublitz de Carga Estrutural**, unindo backend em **Fastify/TypeScript**, motor de alocação em **Python/FastAPI**, frontend em **React** e **PostgreSQL com RLS**. O TCC, com desenvolvimento iniciado em 15 de abril de 2026, foi aprovado com nota máxima em novembro de 2026, utilizando como fonte externa a metodologia publicada na **Revista MundoPM nº 120 (p. 20–27)** — Jorge não é autor da Matriz Bublitz.

<br clear="right" />

---

## ⭐ Projeto em Destaque — Matrify (v4.0.5)

> **[📂 Ver Showcase, Arquitetura e Prints](https://github.com/JorgeBublitz/Matrify-Showcase)** · **[🚀 Acessar Plataforma](https://tcc-matrify.vercel.app)** · **[🧪 Testar grátis (Plano Free)](https://tcc-matrify.vercel.app/cadastro)** · **[📖 Docs da API Pública](https://tcc-matrify.vercel.app/docs)** · **[📰 Artigo — MundoPM nº 120](https://projectdesignmanagement.com.br/produto/revista120/)** · **[🎥 Demonstrações no YouTube](https://www.youtube.com/@j0rg3_33)**

Plataforma corporativa de planejamento e execução de roadmaps de software que substitui estimativas arbitrárias por **capacidade produtiva real das equipes**:

- **Matriz Bublitz:** fases classificadas na escala discreta `2, 3, 5, 8, 13, 21` pts + modo opcional **SRE / Manutenção (`1 pt`)**, capacidade livre inteira por equipe (`1..500` pts/período, `Math.ceil`) e **Calculadora por Composição de Squad** (`Estagiário=3 · Júnior=5 · Pleno=8 · Sênior=12 · Tech Lead=8` pts/sprint).

- **Motor Matemático Determinístico:** microserviço *stateless* em **Python/FastAPI** separado das operações transacionais ACID no backend **Node/Fastify + Prisma**, com bloqueios `SELECT ... FOR UPDATE` e `409 Conflict` em concorrência.

- **Roadmap Studio & Calibração:** Gantt estilo Linear/Notion com barras proporcionais, pausas/retomadas auditáveis com histórico de prioridade por fatia, comparador de versões (`v1..vN`), exportação PNG/PDF executiva e i18n 100% (`pt-BR`, `en-US`, `es-ES`).

- **Plano Free aberto (v3.2):** auto-cadastro em `/cadastro` com **Cloudflare Turnstile** ou **GitHub OAuth2**, workspace isolado (15 gerações/mês, 30 modificações/mês, até 2 equipes, até 15 fases por chamada) e conformidade **LGPD** (`/privacidade` e `/termos`).

- **API Pública v1 (v3.2):** `POST /api/v1/public/roadmaps/plan` via `X-API-Key`/`Bearer` (até 5 chaves em hash SHA-256), cota mensal unificada entre site e API, rate limit distribuído em **Upstash Redis** (10 req/min), borda **Cloudflare Workers** e documentação interativa em `/docs`.

- **Qualidade & DevSecOps (11 gates):** **1.050+ verificações automatizadas** (1.048 testes — 857 backend Vitest + 99 motor Python pytest + 92 frontend — + **8 jornadas E2E Playwright**), **OWASP ZAP DAST**, **Semgrep**, **Bandit**, **Trivy**, **Gitleaks**, `25/25` tabelas com **PostgreSQL RLS**, `16/16` constraints `CHECK` validadas e `9` *partial indexes*.

![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python / FastAPI](https://img.shields.io/badge/Python%20%2F%20FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL RLS](https://img.shields.io/badge/PostgreSQL%20RLS-316192?style=flat-square&logo=postgresql&logoColor=white)
![Testes-1.050+ verificações](https://img.shields.io/badge/Testes-1050%2B%20verifica%C3%A7%C3%B5es%20(935%20%2B%208%20E2E)-059669?style=flat-square)

---

## 🛠️ Tecnologias & Ferramentas

### **Backend, Dados & Mensageria:**

![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/fastify-%23000000.svg?style=for-the-badge&logo=fastify&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/Rabbitmq-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)

### **Mobile, Frontend & Qualidade / DevOps:**

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)
![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white)
![Vitest](https://img.shields.io/badge/vitest-%236E9F18.svg?style=for-the-badge&logo=vitest&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-%230A9EDC.svg?style=for-the-badge&logo=pytest&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)

### **Especialidades:**

- ⚡ **Concorrência & Sistemas Distribuídos:** reservas anti-overselling com constraint `UNIQUE` no PostgreSQL, Seat Holds atômicos em Redis Lua, Transactional Outbox com lease (`FOR UPDATE SKIP LOCKED`), DLQ com reprocessamento e idempotência concorrente com hash SHA-256 canônico.
- 🔐 **Segurança & Auth:** JWT com refresh tokens em hash SHA-256, rotação concorrente atômica, revogação por detecção de reuso, PostgreSQL RLS, anti-IDOR, rate limiting e RBAC.
- ✅ **Qualidade & Observabilidade:** **11 repositórios públicos com CI no GitHub Actions** (PostgreSQL, MongoDB, Redis e RabbitMQ reais nos testes de integração), métricas Prometheus, logs JSON estruturados e Docker Compose.

---

## 📌 Outros Projetos no GitHub

| [🎟️ Bilheteria-API — Distributed Ticketing Engine](https://github.com/JorgeBublitz/Bilheteria-API)<br>Motor de reservas concorrentes em TypeScript/Express 5: `Idempotency-Key` concorrente (hash SHA-256 canônico), Seat Hold com TTL via Redis Lua, anti-overselling com constraint `UNIQUE` no PostgreSQL 17, Transactional Outbox + DLQ no RabbitMQ, métricas Prometheus/Grafana, teste de carga k6 e **28 testes no CI** (16 unitários + 5 distribuídos + 7 de integração).<br>![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white) ![CI](https://github.com/JorgeBublitz/Bilheteria-API/actions/workflows/ci.yml/badge.svg) | [🎬 TrackFlix-API](https://github.com/JorgeBublitz/TrackFlix-API)<br>API REST versionada de filmes e séries (**31 endpoints**): listas públicas/privadas (TMDB), comentários e amigos. Access/Refresh Tokens com hash SHA-256 e revogação por reuso, Swagger, Docker e testes de integração (Vitest + Supertest) com PostgreSQL no CI.<br>![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![CI](https://github.com/JorgeBublitz/TrackFlix-API/actions/workflows/ci.yml/badge.svg) |
| --- | --- |
| [📱 AniPulse — Letterboxd de Animes (Showcase)](https://github.com/JorgeBublitz/AniPulse-Showcase)<br>App Flutter + Supabase (Auth com Google OAuth, **RLS em 3 tabelas + view** `security_invoker`, Offline-First LRU de 80 páginas, APK release de **11,9 MB**) com ADRs públicos, schema SQL e **11 testes Flutter** + testes SQL de RLS/triggers. *Showcase com prints e arquitetura — sem demo pública no momento; walkthrough ao vivo em entrevistas.*<br>![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white) ![PostgreSQL RLS](https://img.shields.io/badge/PostgreSQL%20RLS-4169E1?logo=postgresql&logoColor=white) ![CI](https://github.com/JorgeBublitz/AniPulse-Showcase/actions/workflows/ci.yml/badge.svg) | [✅ TaskTrack (Full-Stack)](https://github.com/JorgeBublitz/TaskTrack)<br>Gerenciador de tarefas full-stack com JWT, isolamento anti-IDOR por usuário, filtros por status/prioridade/tag, reordenação persistida (drag-and-drop) e tema claro/escuro em Express 5, MongoDB 7 e React 19, com typecheck e lint no CI.<br>![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Express 5](https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![CI](https://github.com/JorgeBublitz/TaskTrack/actions/workflows/ci.yml/badge.svg) |
| [🔎 Busca-Inteligente-Labs](https://github.com/JorgeBublitz/Busca-Inteligente-Labs)<br>Motores de busca em Python: TF-IDF do zero, busca híbrida BM25 + embeddings com fusão RRF e Cross-Encoder, benchmark reproduzível (Recall@k, MRR, NDCG@k), pytest e CI.<br>![Python](https://img.shields.io/badge/Python-3670A0?logo=python&logoColor=ffdd54) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![CI](https://github.com/JorgeBublitz/Busca-Inteligente-Labs/actions/workflows/ci.yml/badge.svg) | [🎭 Entre Máscaras — Noite Carmesim (Kotlin / Android)](https://github.com/JorgeBublitz/Entre-Mascaras)<br>Jogo presencial (pass-and-play) de dedução social em Kotlin + Jetpack Compose + Room, com motor determinístico, **36 classes**, 4 facções, blefes, 12 presságios da lua e **6 suítes JUnit** no CI.<br>![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white) ![CI](https://github.com/JorgeBublitz/Entre-Mascaras/actions/workflows/ci.yml/badge.svg) |
| [🏥 Sustema-Hospital-API](https://github.com/JorgeBublitz/Sustema-Hospital-API)<br>API de gestão hospitalar: pacientes, agendamentos multiprofissionais, RBAC (4 perfis), Swagger, Docker Compose e testes de integração (Vitest + Supertest) com PostgreSQL no CI.<br>![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![CI](https://github.com/JorgeBublitz/Sustema-Hospital-API/actions/workflows/ci.yml/badge.svg) | [🐾 Petora-Vet-API](https://github.com/JorgeBublitz/Petora-Vet-API)<br>Gestão de petshop com clínica veterinária: tutores, pets, consultas e agendamentos com RBAC, Swagger, Docker Compose e testes de integração (Vitest + Supertest) no CI.<br>![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![CI](https://github.com/JorgeBublitz/Petora-Vet-API/actions/workflows/ci.yml/badge.svg) |
| [🔐 Node-JWT-Auth-API](https://github.com/JorgeBublitz/Node-JWT-Auth-API)<br>Serviço reutilizável de autenticação JWT: cadastro, login, refresh token com rotação/revogação, Swagger, Docker e testes de integração (Vitest + Supertest) com PostgreSQL no CI.<br>![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![CI](https://github.com/JorgeBublitz/Node-JWT-Auth-API/actions/workflows/ci.yml/badge.svg) | [🛒 Nexus-Tech (.NET 8)](https://github.com/JorgeBublitz/Nexus-Tech)<br>API REST de e-commerce em C# / .NET 8 com gestão de produtos e pedidos com baixa atômica de estoque, Swagger/OpenAPI, **10 testes xUnit** e Docker multi-stage.<br>![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?logo=dotnet&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![CI](https://github.com/JorgeBublitz/Nexus-Tech/actions/workflows/ci.yml/badge.svg) |
| [⚡ Pokedex-API (FastAPI)](https://github.com/JorgeBublitz/Pokedex-API)<br>API REST em Python + FastAPI + Pydantic v2 integrada à PokéAPI, com cache LRU, retentativas, **6 testes pytest**, headers de segurança, Docker e CI.<br>![Python](https://img.shields.io/badge/Python-3670A0?logo=python&logoColor=ffdd54) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![CI](https://github.com/JorgeBublitz/Pokedex-API/actions/workflows/ci.yml/badge.svg) | |

## 🤝 Vamos nos conectar?

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jorgebublitz6/)
[![Instagram](https://img.shields.io/badge/-Instagram-%23E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/j0rge_33/)
[![YouTube](https://img.shields.io/badge/-YouTube-%23FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@j0rg3_33)
[![Gmail](https://img.shields.io/badge/-Gmail-%23D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:bublitzjorge3@gmail.com)

![Footer Banner](https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0b5ed7,100:059669&height=90&section=footer)
