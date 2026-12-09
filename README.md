<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0b5ed7,100:059669&height=180&section=header&text=Jorge%20Bublitz&fontSize=64&fontColor=ffffff&desc=Backend%20Developer%20%E2%80%A2%20Node.js%20%7C%20TypeScript%20%7C%20Python&descAlignY=72&animation=fadeIn" alt="Jorge Bublitz — Backend Developer">
</div>

<p align="center">
  <a href="https://github.com/JorgeBublitz/Matrify-Showcase">
    <img src="https://img.shields.io/badge/Projeto%20Principal-Matrify%20Showcase-059669?style=for-the-badge&logo=github&logoColor=white" alt="Matrify Showcase" />
  </a>
  <a href="https://github.com/JorgeBublitz/AniPulse-Showcase">
    <img src="assets/badge-anipulse.svg" alt="AniPulse Showcase" />
  </a>
  <a href="https://tcc-matrify.vercel.app">
    <img src="https://img.shields.io/badge/App%20ao%20Vivo-tcc--matrify.vercel.app-0b5ed7?style=for-the-badge&logo=vercel&logoColor=white" alt="Matrify Live" />
  </a>
  <a href="https://www.linkedin.com/in/jorgebublitz6/">
    <img src="https://img.shields.io/badge/LinkedIn-jorgebublitz6-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

> Estudante de Ciência da Computação na UNIPÊ (2023–2027), João Pessoa/PB.  
> Desenvolvedor Back-end (**Node.js/TypeScript** e **Python/FastAPI**) · Buscando estágio ou vaga júnior.  
> Projeto principal: **[Matrify](https://github.com/JorgeBublitz/Matrify-Showcase)** — plataforma de planejamento de roadmaps por capacidade.

## 👋 Sobre Mim

<img align="right" src="assets/profile-hero.gif" width="260" alt="Luffy Gear 5" />

Olá! Sou o **Jorge Bublitz**, estudante de **Ciência da Computação no UNIPÊ** (João Pessoa, PB) e desenvolvedor **Backend & Full-Stack** focado em **Node.js, TypeScript e Python**.

Projeto e evoluo sistemas com foco em **consistência de dados, concorrência e resiliência**: APIs REST em camadas (**Fastify/Express, Prisma, PostgreSQL e MongoDB**), coordenação distribuída (**Redis Lua, RabbitMQ com Publisher Confirms, Transactional Outbox/Inbox e Sagas**), segurança (**JWT com hash SHA-256, rotação atômica e PostgreSQL RLS**) e pipelines de **CI/CD com Docker e GitHub Actions** (11 repositórios públicos com CI verde).

No TCC, desenvolvo em equipe o **[Matrify](https://github.com/JorgeBublitz/Matrify-Showcase)** — uma plataforma de planejamento de roadmaps por capacidade baseada na **Matriz Bublitz de Carga Estrutural**, unindo backend em **Fastify/TypeScript**, motor de alocação em **Python/FastAPI**, frontend em **React** e **PostgreSQL com RLS**.

<br clear="right" />

---

## ⭐ Projeto em Destaque — Matrify (v3.1)

> **[📂 Ver Showcase, Arquitetura e Prints](https://github.com/JorgeBublitz/Matrify-Showcase)** &nbsp;·&nbsp; **[🚀 Acessar Plataforma](https://tcc-matrify.vercel.app)** &nbsp;·&nbsp; **[🎥 Demonstrações no YouTube](https://www.youtube.com/@j0rg3_33)**

Plataforma corporativa de planejamento e execução de roadmaps de software que substitui estimativas arbitrárias por **capacidade produtiva real das equipes**:

- **Matriz Bublitz + v3.1:** fases classificadas na escala discreta `2..21` pts + modo opcional **SRE / Manutenção (`1 pt`)**, capacidade livre inteira por equipe (`1..500` pts/período, `Math.ceil`) e **Calculadora por Composição de Squad** (`Jr=5 · Pl=8 · Sr=12` pts/sprint).
- **Motor Matemático Determinístico:** microserviço *stateless* em **Python/FastAPI** separado das operações transacionais ACID no backend **Node/Fastify + Prisma**, com bloqueios `SELECT ... FOR UPDATE` e `409 Conflict` em concorrência.
- **Roadmap Studio & Calibração:** Gantt estilo Linear/Notion com barras proporcionais, pausas/retomadas auditáveis com histórico de prioridade por fatia, comparador de versões (`v1..vN`), exportação PNG/PDF executiva e i18n 100% (`pt-BR`, `en-US`, `es-ES`).
- **Qualidade & DevSecOps (`11/11` CI):** **901 testes automatizados** + **8 jornadas E2E Playwright** + **OWASP ZAP DAST**, **Semgrep**, **Bandit**, **Trivy**, **Gitleaks**, `21/21` tabelas com **PostgreSQL RLS**, `16/16` constraints `CHECK` validadas e `9` *partial indexes*.

<p align="left">
  <img src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Python%20%2F%20FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL%20RLS-316192?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Testes-901%20%2B%208%20E2E-059669?style=flat-square" />
</p>

---

## 🛠️ Tecnologias & Ferramentas

### **Backend, Dados & Mensageria:**
<p align="left">
  <img src="https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/fastify-%23000000.svg?style=for-the-badge&logo=fastify&logoColor=white" />
  <img src="https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB" />
  <img src="https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" />
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" />
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" />
</p>

### **Mobile, Frontend & Qualidade / DevOps:**
<p align="left">
  <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" />
  <img src="https://img.shields.io/badge/flutter-%2302569B.svg?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/vitest-%236E9F18.svg?style=for-the-badge&logo=vitest&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-%230A9EDC.svg?style=for-the-badge&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

### **Especialidades:**
* ⚡ **Concorrência & Sistemas Distribuídos:** `seat_claims` transacionais no PostgreSQL, Saga com reconciliação e estorno idempotente, Transactional Outbox com lease (`FOR UPDATE SKIP LOCKED`), Inbox idempotente, Redis Lua locks e RabbitMQ com Publisher Confirms.
* 🔐 **Segurança & Auth:** JWT com refresh tokens em hash SHA-256, rotação concorrente atômica, revogação por detecção de reuso, PostgreSQL RLS, anti-IDOR, rate limiting e RBAC.
* ✅ **Qualidade & Observabilidade:** **11 repositórios com CI verde** (PostgreSQL, MongoDB, Redis e RabbitMQ reais no GitHub Actions), testes multi-processo, métricas Prometheus (histogramas p95/p99), logs JSON estruturados e Docker Compose escalável.

---

## 📌 Outros Projetos no GitHub

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Bilheteria-API">🎟️ Bilheteria-API — Distributed Ticketing Engine</a></h4>
      <p>Motor distribuído em TypeScript/Express 5 com PostgreSQL 17 (<code>seat_claims</code>, Outbox/Inbox, migrations versionadas), Redis Lua, RabbitMQ Publisher Confirms, Saga com reconciliação/estorno, Nginx LB, histogramas Prometheus e 14 testes multi-processo no CI.</p>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" height="20"> <img src="https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Bilheteria-API/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Bilheteria-API/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/TrackFlix-API">🎬 TrackFlix-API</a></h4>
      <p>Backend de filmes e séries com listas, comentários e amigos. Refresh tokens em hash SHA-256 com rotação concorrente atômica e revogação por reuso, Swagger, Docker e 36 testes com PostgreSQL no CI.</p>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/TrackFlix-API/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/TrackFlix-API/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/AniPulse-Showcase">📱 AniPulse — Letterboxd de Animes (Showcase)</a></h4>
      <p>App Flutter + Supabase (Auth, Google OAuth, RLS em 6 tabelas, Offline-First LRU, APK 12 MB) com ADRs públicos, schema SQL e suíte automatizada de testes RLS + Triggers em PostgreSQL 17 no CI.</p>
      <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL%20RLS-4169E1?logo=postgresql&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/AniPulse-Showcase/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/AniPulse-Showcase/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/TaskTrack">✅ TaskTrack (Full-Stack)</a></h4>
      <p>Gerenciador de tarefas full-stack com JWT, rate limiting, testes de integração anti-IDOR com MongoDB 7, drag-and-drop persistido e tema claro/escuro em Express 5, MongoDB e React 19.</p>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white" height="20"> <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" height="20"> <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/TaskTrack/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/TaskTrack/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Busca-Inteligente-Labs">🔎 Busca-Inteligente-Labs</a></h4>
      <p>Motores de busca em Python: TF-IDF do zero, busca híbrida BM25 + embeddings reais, benchmark reproduzível (Recall@k, MRR, NDCG@k), pytest e CI.</p>
      <img src="https://img.shields.io/badge/Python-3670A0?logo=python&logoColor=ffdd54" height="20"> <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Busca-Inteligente-Labs/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Busca-Inteligente-Labs/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Entre-Mascaras">🎭 Entre Máscaras — Noite Carmesim (Kotlin / Android)</a></h4>
      <p>Jogo presencial (pass-and-play) de dedução social em Kotlin + Jetpack Compose + Room, com 36 classes, 4 facções, blefes, presságios da lua e 6 suítes JUnit no CI.</p>
      <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Entre-Mascaras/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Entre-Mascaras/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Sustema-Hospital-API">🏥 Sustema-Hospital-API</a></h4>
      <p>API de gestão hospitalar: pacientes, agendamentos multiprofissionais, RBAC (4 perfis), Swagger, Docker Compose e 16 testes com PostgreSQL no CI.</p>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Sustema-Hospital-API/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Sustema-Hospital-API/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Petora-Vet-API">🐾 Petora-Vet-API</a></h4>
      <p>Gestão de petshop com clínica veterinária: tutores, pets, consultas e agendamentos com RBAC, Swagger, Docker Compose e 17 testes no CI.</p>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Petora-Vet-API/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Petora-Vet-API/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Node-JWT-Auth-API">🔐 Node-JWT-Auth-API</a></h4>
      <p>Serviço reutilizável de autenticação JWT: cadastro, login, refresh token com rotação/revogação, Swagger, Docker e 10 testes com PostgreSQL no CI.</p>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Node-JWT-Auth-API/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Node-JWT-Auth-API/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Nexus-Tech">🛒 Nexus-Tech (.NET 8)</a></h4>
      <p>API REST de e-commerce em C# / .NET 8 com gestão de produtos e pedidos, Swagger/OpenAPI, testes xUnit e Docker multi-stage.</p>
      <img src="https://img.shields.io/badge/.NET%208-512BD4?logo=dotnet&logoColor=white" height="20"> <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Nexus-Tech/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Nexus-Tech/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Pokedex-API">⚡ Pokedex-API (FastAPI)</a></h4>
      <p>API REST assíncrona em Python + FastAPI + Pydantic v2 integrada à PokéAPI, com testes pytest, headers de segurança, Docker e CI.</p>
      <img src="https://img.shields.io/badge/Python-3670A0?logo=python&logoColor=ffdd54" height="20"> <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Pokedex-API/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Pokedex-API/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

## 🤝 Vamos nos conectar?

<div align="left">
  <a href="https://www.linkedin.com/in/jorgebublitz6/" target="_blank">
    <img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white">
  </a>
  <a href="https://www.instagram.com/j0rge_33/" target="_blank">
    <img src="https://img.shields.io/badge/-Instagram-%23E4405F?style=for-the-badge&logo=instagram&logoColor=white">
  </a>
  <a href="https://www.youtube.com/@j0rg3_33" target="_blank">
    <img src="https://img.shields.io/badge/-YouTube-%23FF0000?style=for-the-badge&logo=youtube&logoColor=white">
  </a>
  <a href="mailto:bublitzjorge3@gmail.com">
    <img src="https://img.shields.io/badge/-Gmail-%23D14836?style=for-the-badge&logo=gmail&logoColor=white">
  </a>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0b5ed7,100:059669&height=90&section=footer" alt="Footer Banner">
</div>
