# 📘 Book Companion — Claude Code: la guida pratica

Questo repo è il **codice companion ufficiale** della **Parte V (cap. 11-16)** del libro **Claude Code: la guida pratica** di Hidran Arias — il progetto **Photogallery**, un'app full-stack costruita con Spec Driven Development da zero al deploy.

> 📚 **Italiano:** *Claude Code: la guida pratica* — disponibile su Amazon.it
>
> 📚 **English:** *Claude Code: The Practical Guide* — available on Amazon.com

**Stack:** Laravel 13 (backend) + React 19 + Vite (frontend) + MySQL + Filament (admin panel) + S3 (storage).

> ⚠️ Il libro nei primi capitoli menziona NestJS come ipotesi iniziale; durante l'iterazione delle spec è stato scelto Laravel (vedi cap. 11 § 11.1 sulla scelta dello stack). Il workflow SDD è identico cross-stack.

---

## 🗺️ Branch per sezione del libro

Ogni branch è uno **snapshot del progetto al termine di una fase del libro**. Clona il branch corrispondente al punto del libro dove ti trovi per vedere esattamente quei file (e solo quelli).

| Cap. libro | Branch | File | Cosa contiene |
|---|---|---|---|
| **Cap. 11** Dal prompt al brief | [`book/cap-11-prompts-and-spec`](https://github.com/hidran/claude-code-book-photogallery/tree/book/cap-11-prompts-and-spec) | 10 | Megaprompt iniziale, `SPEC.md`, `SPEC-original.md`, `PROMPT.md`, refinement docs (DB + API), `claude-code-build-workflow.md`. **Nessun codice ancora** — solo iterazione spec. |
| **Cap. 12** SDD: i 3 file canonici | [`book/cap-12-sdd-three-files`](https://github.com/hidran/claude-code-book-photogallery/tree/book/cap-12-sdd-three-files) | 13 | Sopra **+** `docs/REQUIREMENTS.md`, `docs/DESIGN.md`, `docs/TASKS.md` — i tre file canonici di SDD pronti per essere eseguiti. **CLAUDE.md** aggiornato. |
| **Cap. 13 § Wave 1** Backend foundation | [`book/cap-13-wave-1-backend`](https://github.com/hidran/claude-code-book-photogallery/tree/book/cap-13-wave-1-backend) | 110 | Sopra **+** scaffold Laravel 13, modelli Eloquent, migrazioni DB con FK e indici, factory, observer, **Laravel Sail** (MariaDB, Redis, MailPit, MinIO). |
| **Cap. 13 § Wave 2** API layer | [`book/cap-13-wave-2-api`](https://github.com/hidran/claude-code-book-photogallery/tree/book/cap-13-wave-2-api) | 154 | Sopra **+** API controllers (Auth, Photo, Album, Tag, Favorite), policies, form requests, API resources, error envelope, ETag middleware, rate limits, **CI/CD GitHub Actions** per backend+frontend. |
| **Cap. 14** Feature in corsa | [`book/cap-14-phases-complete`](https://github.com/hidran/claude-code-book-photogallery/tree/book/cap-14-phases-complete) | 290 | Sopra **+** **Phases 3-14**: admin panel **Filament**, frontend SPA React, **batch processing pipeline** con S3, registrazione utente, **foto preferite**, tooling completo, design tokens. |
| **Cap. 15** QA + Multi-LLM Review | [`book/cap-15-post-review-fixes`](https://github.com/hidran/claude-code-book-photogallery/tree/book/cap-15-post-review-fixes) | 289 | Sopra **+** tutte le **fix di code review** (3 CRITICAL + 7 HIGH, 14 MEDIUM + 7 LOW, plus EXIF leak fix con signed routes). DESIGN.md sincronizzato con l'implementazione reale. **= main** |
| **Cap. 16** Deploy AWS | _(in arrivo)_ | — | Branch `book/cap-16-aws-deploy` sarà aggiunto quando il deploy AWS verrà completato. Per ora vedi cap. 16 nel libro per la pianificazione (architettura ECS + RDS + S3 + CloudFront + CloudFormation). |
| _ultima versione_ | [`main`](https://github.com/hidran/claude-code-book-photogallery) | 289+ | Stato corrente del progetto — coincide con `book/cap-15-post-review-fixes` finché il cap. 16 non sarà aggiunto. |

---

## 🚀 Quick start (qualunque branch dal cap. 13 in poi)

```bash
git clone -b book/cap-13-wave-2-api https://github.com/hidran/claude-code-book-photogallery.git photogallery
cd photogallery

# Backend Laravel con Sail (Docker)
cd backend
cp .env.example .env
./vendor/bin/sail up -d
./vendor/bin/sail artisan migrate --seed
./vendor/bin/sail artisan key:generate

# Frontend Vite (in un altro terminale)
cd ../frontend
pnpm install        # o npm install
pnpm dev            # http://localhost:5173
```

Test:
```bash
# Backend
cd backend && ./vendor/bin/sail test          # Pest

# Frontend
cd frontend && pnpm test                       # Vitest
cd frontend && pnpm test:e2e                   # Playwright (richiede backend up)
```

Per i branch **cap-11 e cap-12** non serve setup — sono solo documenti Markdown (spec, requirements, design, tasks). Leggi:

```bash
git clone -b book/cap-12-sdd-three-files https://github.com/hidran/claude-code-book-photogallery.git
cd claude-code-book-photogallery
less docs/REQUIREMENTS.md
less docs/DESIGN.md
less docs/TASKS.md
less CLAUDE.md
```

---

## 📦 Stack completo (al cap. 14+)

| Strato | Strumenti |
|---|---|
| Backend | Laravel 13, PHP 8.4, MariaDB 11.4, Redis, Pest (test) |
| Frontend | React 19, TypeScript, Vite, TailwindCSS, Vitest, Playwright (e2e) |
| Admin | Filament 5 |
| Storage | S3 (MinIO in dev, AWS S3 in prod) |
| Auth | Laravel Sanctum + token abilities |
| Mail | MailPit (dev), SES (prod) |
| Pipeline foto | Queue + Worker (batch processing) |
| CI/CD | GitHub Actions (PHP 8.4 + Node 22) |
| Pre-commit | Lefthook + Pint + Prettier |
| Deploy (cap. 16) | AWS ECS Fargate + RDS + S3 + CloudFront + CloudFormation |

---

## 📋 Documentazione in `docs/`

Su `main` (e cap-14/15) trovi i documenti SDD canonici + extras:

- `docs/REQUIREMENTS.md` — requirements funzionali e non-funzionali
- `docs/DESIGN.md` — architettura, schema DB, API contracts, error envelope, ETag, policies (~280 pagine)
- `docs/TASKS.md` — task atomici per fase con dipendenze e parallel/sequential markers
- `docs/PARALLEL-WORKFLOW.md` — come parallelizzare task con sub-agents
- `docs/SPEC-REVIEW.md`, `docs/SPEC-VALIDATION.md`, `docs/SPEC-COVERAGE.md` — audit critici sulla spec
- `docs/REVIEW-FIXES.md` — log delle fix dopo code review wave
- `docs/BATCH-*.md` — log delle wave di esecuzione (4 batch tra 28 aprile e 1 maggio)

---

## 📜 Licenza

Codice MIT — riusabile liberamente nei tuoi progetti, attribuzione gradita.

---

## 🔗 Link utili

- 📖 Libro su Amazon: (link al lancio)
- 🔗 Repo companion landing page (cap. 10): https://github.com/hidran/fluentaipro-claude-andingpage
- 💬 Discord community Superpowers: vedi Appendice D del libro
- 🐛 Errata / bug: apri una issue su questo repo con label `errata`

---

**Repo aggiornato:** 2026-05-18
