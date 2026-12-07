# Campus Service Platform

[![Java 17](https://img.shields.io/badge/Java-17-orange.svg)](https://openjdk.org/projects/jdk/17/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Vue 3](https://img.shields.io/badge/Vue-3-42b883.svg)](https://vuejs.org/)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)

**A three-tier campus student services platform: WeChat Mini Program + Vue 3 admin + Spring Boot 3 API.**

Student services — leave requests, notices, party progress, templates, and a searchable knowledge base — are often spread across chat groups, Excel sheets, and paper forms. This project puts them behind one API with role-aware clients, so students, student cadres, counselors, and administrators each see only what they need.

## Features

- **Student mini program** — login, home dashboard, knowledge base, template downloads, party progress, leave applications, notices, and profile.
- **Counselor / admin web** — approval queue, student import (CSV), counselor registration review, notice publishing and feedback, knowledge base management, audit logs, and party activities.
- **Knowledge base** — Lucene full-text index, PDFBox/POI parsing, optional OCR, optional ONNX local embeddings, versioning, deduplication, synonyms, and recommendation weights.
- **RBAC** — Sa-Token; students/cadres can only use the mini program, counselors/admins can only use the web, and counselor accounts require admin approval.
- **Multi-database** — H2 for zero-setup demos, PostgreSQL for development, Kingbase for domestic-database compatibility; Flyway keeps migrations in sync.
- **Local-first knowledge intelligence** — no external service required; OCR, LaTeX, and ONNX embeddings are optional and degrade gracefully.

## Architecture

```mermaid
flowchart LR
  MP[WeChat Mini Program] --> API[Spring Boot 3 API]
  WEB[Vue 3 Admin] --> API
  API --> DB[(H2 / PostgreSQL / Kingbase)]
  API --> KB[Lucene + ONNX local knowledge base]
  API --> FS[File storage / OCR / LaTeX]
```

## Tech stack

| Layer | Stack |
|---|---|
| Backend | Java 17, Spring Boot 3.2.5, MyBatis-Plus, Sa-Token, Flyway |
| Web | Vue 3, Vite, Vue Router, Pinia, Element Plus, Axios |
| Mini program | WeChat native |
| Knowledge base | Lucene, PDFBox, Apache POI, ONNX Runtime (optional) |
| Databases | H2, PostgreSQL, Kingbase |
| Deployment | Docker Compose, Nginx |

## Quickstart

### Backend — H2 (fastest)

```bash
cd demo
./mvnw spring-boot:run
# Windows: mvnw.cmd spring-boot:run
# http://127.0.0.1:18080
```

The default profile is `h2`, so no external database is required.

### Backend + PostgreSQL (Docker)

```bash
docker compose -f docker-compose.postgres.yml up -d --build
```

### Web admin

```bash
cd web-counselor
npm install
npm run dev
# http://localhost:5173
```

Create `web-counselor/.env.local` if the API is not on the same origin:

```text
VITE_API_BASE_URL=http://127.0.0.1:18080
```

### Mini program

1. Open `miniprogram-1/` in WeChat DevTools.
2. Disable domain validation for local debugging.
3. Set `BASE_URL` in `miniprogram-1/utils/config.js` to your backend address.

### Demo accounts

| Client | Role | Account | Password |
|---|---|---|---|
| Mini program | student | `2023001` | `password` |
| Mini program | student cadre | `2023003` | `password` |
| Web | counselor | `10000001` | `counselor123` |
| Web | admin | `admin` | `admin123` |

> Demo only. Change all seeded accounts and secrets before deploying.

## Project structure

```text
demo/                 Spring Boot API
miniprogram-1/        WeChat Mini Program
web-counselor/        Vue 3 admin
docs/                 API, deployment, requirements
deploy/               Docker / Nginx / knowledge deployment
docker-compose.postgres.yml
```

## Testing

```bash
cd demo && ./mvnw test
# Windows: cd demo; mvnw.cmd test
cd web-counselor && npm run build
```

## Design notes

- **Role-aware clients** — the backend rejects student accounts on the web client and counselor/admin accounts on the mini program; front-end route guards are UX only.
- **Multi-database compatibility** — Flyway migrations and profile-specific configs keep H2, PostgreSQL, and Kingbase aligned.
- **Knowledge base degradation** — if OCR, LaTeX, or ONNX assets are missing, the system falls back to text parsing and local hash embeddings instead of failing to start.
- **Operational safety** — secrets and WeChat AppID/Secret are injected via environment variables; demo accounts are not part of production config.

## Limitations

- Course project; not production-hardened or load-tested.
- Kingbase compatibility is validated manually; CI does not cover it.
- The mini program requires WeChat DevTools and a reachable backend.
- Demo accounts are seeded for local evaluation; change them before deployment.

## 中文简介

学院学生综合服务与党团管理平台，采用“学生小程序 + 辅导员/管理员网页端 + 统一后端 API”的三端架构。后端基于 Spring Boot 3.2.5 + Sa-Token + Flyway，支持 H2 / PostgreSQL / Kingbase 三种数据库；知识库使用 Lucene 全文索引，PDFBox/POI 解析，OCR 与 ONNX 本地语义检索均可选、可降级。项目重点是角色边界、审批闭环、多数据库兼容和本地化知识库，而不是堆页面。

## Contributing

Issues and pull requests are welcome. For larger changes, open an issue first so we can discuss the design and the migration/compatibility plan.

## License

GPL-3.0. See [LICENSE](LICENSE).
