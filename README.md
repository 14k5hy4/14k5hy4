<h1 align="center">Hey, I'm Lakshya 👋</h1>

<p align="center">
  CSE (Data Science) @ Manipal University Jaipur, graduating 2027<br>
  SWE intern at a healthtech startup, freelancing on the side
</p>

<p align="center">
  <a href="https://x.com/Laksh_aghhh"><img src="https://img.shields.io/badge/@Laksh__aghhh-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.linkedin.com/in/14k5hy4/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:vgag566@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
</p>

<p align="center">
  I like building things from scratch until they make sense, like a neural network framework in pure NumPy,<br>
  or a search engine for my own notes because I kept losing them.
</p>

---

## 🔨 What I'm building

### [NeuralKit](https://github.com/14k5hy4/neuralkit)
Neural network framework built from scratch with just NumPy. Dense layers, backprop, SGD with momentum, Adam, dropout, batch norm, data loaders, all from first principles. It's on PyPI, so `pip install neuralkit` actually works.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![PyPI](https://img.shields.io/pypi/v/neuralkit?style=flat-square&label=PyPI&color=3775A9)

### [Second Brain](https://github.com/14k5hy4/second-brain)
My notes, searchable by meaning, because Ctrl+F stopped being enough.

| ✅ Works now | 🚧 Where it's going |
|---|---|
| Splits notes by heading, embeds them locally into ChromaDB, only re-indexes what changed, and never breaks the last good index (154 tests) | An MCP server so Claude can search my notes while I work, keyword + meaning search measured against plain grep, results that know which note replaced which, and a safe inbox where agents draft notes only after I approve |

Long term: notes as claims with dates, so it can answer *"what did I believe on Nov 2?"*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square) ![sentence-transformers](https://img.shields.io/badge/sentence--transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

## 💼 Freelance

### Website + admin panel for a luxury travel company (in progress)
Rebuilding their site: the website and the staff admin panel live in one app (Payload CMS inside Next.js), staff get roles, and URLs carry a language prefix from day one. Enquiries can't get lost: each one is saved first, then emails and the HubSpot sync run with retries, with idempotency keys so nothing sends twice. Soft launch end of December.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Payload CMS](https://img.shields.io/badge/Payload_CMS-000000?style=flat-square&logo=payloadcms&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=flat-square&logo=hubspot&logoColor=white) ![Cloud Run](https://img.shields.io/badge/Cloud_Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

### Website backend for a wellness business (live)
Took the site from "contact form" to a real lead pipeline: enquiries saved to Postgres, emailed to the team, synced to HubSpot with UTM tracking, plus privacy-safe analytics. Also gave it its first CI pipeline and a deploy gate that blocks releases when a database migration is missing. Went from zero tests to 90+.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=flat-square&logo=hubspot&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Cloud Build](https://img.shields.io/badge/Cloud_Build-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

---

## 🧰 Tech I've actually shipped with

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,postgres,fastapi,nextjs,react,tailwind,prisma,docker,gcp,githubactions&perline=12" alt="Tech icons">
</p>

| Area | Tools |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL |
| **Backend** | FastAPI, SQLAlchemy, Alembic, PostgreSQL, Prisma, REST APIs, webhooks |
| **Frontend** | Next.js, React, Tailwind, Zod, TanStack Query |
| **AI/ML** | LLM APIs (Gemini, Groq), RAG, ChromaDB, sentence-transformers, NumPy, prompt engineering |
| **Cloud & DevOps** | Docker, GCP (Cloud Build, Cloud Run, Cloud Monitoring), GitHub Actions |
| **Testing** | pytest, Playwright, TDD |
| **Integrations** | HubSpot, WhatsApp Business API, GA4, Microsoft Clarity |

---

<p align="center"><i>Currently: learning transformers, losing to DSA, and posting about it on <a href="https://x.com/Laksh_aghhh">X</a>.</i></p>
