<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0b5ed7,100:059669&height=180&section=header&text=Jorge%20Bublitz&fontSize=64&fontColor=ffffff&desc=Backend%20Developer%20%E2%80%A2%20Node.js%20%7C%20TypeScript%20%7C%20Python&descAlignY=72&animation=fadeIn" alt="Jorge Bublitz — Backend Developer">
</div>

<p align="center">
  <a href="https://github.com/JorgeBublitz/Matrify-Showcase">
    <img src="https://img.shields.io/badge/Projeto%20Principal-Matrify%20Showcase-059669?style=for-the-badge&logo=github&logoColor=white" alt="Matrify Showcase" />
  </a>
  <a href="https://github.com/JorgeBublitz/AniPulse-Showcase">
    <img src="https://img.shields.io/badge/App%20Mobile-AniPulse%20Showcase-7C5CFF?style=for-the-badge&logo=flutter&logoColor=white" alt="AniPulse Showcase" />
  </a>
  <a href="https://tcc-matrify.vercel.app">
    <img src="https://img.shields.io/badge/App%20ao%20Vivo-tcc--matrify.vercel.app-0b5ed7?style=for-the-badge&logo=vercel&logoColor=white" alt="Matrify Live" />
  </a>
  <a href="https://www.linkedin.com/in/jorgebublitz6/">
    <img src="https://img.shields.io/badge/LinkedIn-jorgebublitz6-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

## 👋 Sobre Mim

<img align="right" src="assets/profile-hero.gif" width="260" alt="Luffy Gear 5" />

Olá! Sou o **Jorge Bublitz**, estudante de **Ciência da Computação no UNIPÊ** (João Pessoa, PB) e desenvolvedor backend focado em **Node.js, TypeScript e Python**.

Construo APIs REST em camadas com **Fastify/Express, Prisma e PostgreSQL**, autenticação segura via **JWT + cookies `httpOnly`**, testes automatizados e pipelines de CI/CD com **Docker e GitHub Actions**.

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

### **Backend & Databases:**
<p align="left">
  <img src="https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E" />
  <img src="https://img.shields.io/badge/fastify-%23000000.svg?style=for-the-badge&logo=fastify&logoColor=white" />
  <img src="https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB" />
  <img src="https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" />
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" />
</p>

### **Mobile & Qualidade / Deploy:**
<p align="left">
  <img src="https://img.shields.io/badge/flutter-%2302569B.svg?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white" />
  <img src="https://img.shields.io/badge/vitest-%236E9F18.svg?style=for-the-badge&logo=vitest&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-%230A9EDC.svg?style=for-the-badge&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Render-%46E3B7.svg?style=for-the-badge&logo=render&logoColor=white" />
</p>

### **Especialidades:**
* 🔐 **Segurança & Auth:** JWT com refresh token rotativo, detecção de reuso, cookies `httpOnly`, rate limiting e RBAC.
* 🏗️ **APIs REST & Arquitetura:** validação em fronteira (Zod / Pydantic v2), transações ACID, tratamento centralizado de erros e OpenAPI.
* ✅ **Qualidade & Entrega:** testes unitários, de integração e E2E com pipelines de CI no GitHub Actions.

---

## 📌 Outros Projetos no GitHub

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/sustema-hospital-api">🏥 Sustema Hospital API</a></h4>
      <p>API de gestão hospitalar: pacientes, agendamentos multiprofissionais, RBAC (4 perfis), Swagger e Docker Compose.</p>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/sustema-hospital-api/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/sustema-hospital-api/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/trackflix-api">🎬 TrackFlix API</a></h4>
      <p>Backend de filmes e séries: favoritos, watchlist, histórico, comentários e amigos. JWT rotativo, 31 endpoints, Swagger e Docker.</p>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/trackflix-api/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/trackflix-api/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/petora-vet-api">🐾 Petora Vet API</a></h4>
      <p>Gestão de petshop com clínica veterinária: tutores, pets, consultas e agendamentos com RBAC, Swagger e Docker Compose.</p>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/petora-vet-api/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/petora-vet-api/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/node-jwt-auth-api">🔐 Node JWT Auth API</a></h4>
      <p>Serviço reutilizável de autenticação JWT: cadastro, login, refresh token com rotação/revogação, Swagger e Docker.</p>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" height="20"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/node-jwt-auth-api/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/node-jwt-auth-api/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/AniPulse-Showcase">📱 AniPulse — Letterboxd de Animes (Showcase)</a></h4>
      <p>App Flutter + Supabase (Auth, Google OAuth, RLS) com Diário cronológico, Top 4 Favoritos, Listas ranqueadas, dubladores PT-BR, Offline-First LRU e APK 12 MB.</p>
      <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white" height="20"> <img src="https://img.shields.io/badge/GraphQL-E10098?logo=graphql&logoColor=white" height="20">
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/TaskTrack">✅ TaskTrack (Full-Stack)</a></h4>
      <p>Gerenciador de tarefas full-stack com JWT, rate limiting, testes de integração anti-IDOR, drag-and-drop persistido e tema claro/escuro em Express 5, MongoDB e React.</p>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white" height="20"> <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" height="20"> <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/TaskTrack/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/TaskTrack/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Bilheteria-API">🎟️ Bilheteria-API — Distributed Ticketing Engine</a></h4>
      <p>Motor distribuído de reserva de ingressos em TypeScript/Express 5 com Idempotency-Key concorrente, Seat Hold TTL, Transactional Outbox + DLQ, Prometheus/Grafana, Docker e k6.</p>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Redis%20%2F%20RabbitMQ-DC382D?logo=redis&logoColor=white" height="20"> <img src="https://img.shields.io/badge/k6-7D64FF?logo=k6&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Bilheteria-API/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Bilheteria-API/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Nexus-Tech">🛒 Nexus-Tech (.NET 8)</a></h4>
      <p>API REST de e-commerce em C# / .NET 8 com gestão de produtos e pedidos, Swagger/OpenAPI, 10 testes xUnit e Docker multi-stage.</p>
      <img src="https://img.shields.io/badge/.NET%208-512BD4?logo=dotnet&logoColor=white" height="20"> <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" height="20">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Busca-Inteligente-Labs">🔎 Busca-Inteligente-Labs</a></h4>
      <p>Motores de busca em Python: TF-IDF do zero, busca híbrida BM25 + embeddings, métricas offline (Recall@k, MRR, NDCG@k), pytest e CI.</p>
      <img src="https://img.shields.io/badge/Python-3670A0?logo=python&logoColor=ffdd54" height="20"> <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Busca-Inteligente-Labs/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Busca-Inteligente-Labs/actions/workflows/ci.yml/badge.svg" height="18"></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/JorgeBublitz/Noite-Carmesim">🧛 Noite-Carmesim (Kotlin / Android)</a></h4>
      <p>Jogo nativo de dedução social gótica em Kotlin + Jetpack Compose + Room, com motor determinístico de regras e 5 suítes JUnit no CI.</p>
      <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white" height="20"> <img src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white" height="20">
      <br>
      <a href="https://github.com/JorgeBublitz/Noite-Carmesim/actions/workflows/ci.yml"><img src="https://github.com/JorgeBublitz/Noite-Carmesim/actions/workflows/ci.yml/badge.svg" height="18"></a>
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
