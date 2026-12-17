<p align="center">
  <a href="https://github.com/AlhusseinAliAlhaidari">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=24&pause=1600&color=2196F3&center=true&vCenter=true&width=800&lines=Al-Hussein+Ali+Al-Haidari;Flutter+%7C+AI+Agents+%7C+Saudi+Integrations" alt="Al-Hussein Ali Al-Haidari — Flutter, AI agents, and Saudi integrations">
  </a>
</p>

<p align="center">
  <a href="README.ar.md"><img src="https://img.shields.io/badge/العربية-اقرأ_باللغة_العربية-2196F3?style=flat-square" alt="اقرأ باللغة العربية"></a>
</p>

<p align="center">
  <strong>Building production-ready mobile applications, scalable systems, and AI agents for Saudi Arabia and the GCC.</strong><br>
  Remote · UTC+3 · UST (Information Technology, 2026)
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/alhusseinalhaidari"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin" alt="Connect on LinkedIn"></a>
  <a href="mailto:alhusseinalhaidari@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://alhussain-alhaidari.me"><img src="https://img.shields.io/badge/Portfolio-Visit-2196F3?style=flat-square" alt="Visit portfolio"></a>
  <a href="https://huggingface.co/alhussainAlhaidari"><img src="https://img.shields.io/badge/Hugging_Face-Models-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Hugging Face models"></a>
</p>

---

## Professional Experience

### Lead Developer — Joun (Contract) · Astool Soft
**2025–2027** · [Team profile](https://www.astoolsoft.com/about) · [Platform](https://joun.sa/)

Lead mobile developer for a Saudi ride-hailing platform, delivering rider and captain apps alongside backend services and production integrations with national compliance and payment providers.

- **TGA Wasl:** Real-time fleet data streaming to the Transport General Authority's compliance platform ([documentation](https://elm.sa/ar/our-business/digital-products/Documents/En/wasl%20EN.pdf)).
- **Elm / Yakeen:** AI-assisted face verification and document authenticity checks against Saudi National Information Center records ([provider](https://uapi.sa/UapiServiceProviders/SP014)).
- **mada:** In-app payment gateway integration.
- **Mora SMS:** OTP authentication and transactional notifications via a licensed Saudi SMS provider ([API](https://home.mora-sa.com/mora-sms-api/)).
- Built real-time chat for riders, captains, and administrators, plus document management for drivers, vehicles, and employees.
- Collaborated with a cross-functional team and integrated multiple external APIs.

### Mobile Developer (Contributor) — Lost & Found App
**2025–Present** · [Google Play](https://play.google.com/store/apps/details?id=com.egad.mafqudati.yememapp)

Contributing to a published consumer app with **10,000+ downloads** and **220+ reviews**. Built core Flutter features and Laravel backend modules. Current work includes user accounts and login, a platform commission system, and a mediated communication layer that prevents direct contact between parties.

---

## Featured Projects

| Project | Role | Stack | Status |
|---|---|---|---|
| [Joun](https://joun.sa/) · [Play Store](https://play.google.com/store/apps/details?id=sa.joun.male.user) | Lead Mobile Developer | Flutter · Laravel · Elm · Wasl · mada | Production (Pre-Launch) |
| [Ahjezli AI Agent](https://ahjezli-frontend.vercel.app/#/welcome) | Creator | Python · LangGraph · Groq · FastAPI | Live demo |
| [Lost & Found](https://play.google.com/store/apps/details?id=com.egad.mafqudati.yememapp) | Mobile Developer (Contributor) | Flutter · Laravel | 10K+ downloads |
| [Aafiya OS](https://aafiya-os.vercel.app) | Full-stack | JavaScript · Firebase · PWA | Live preview |
| [Abjad Kids](https://abjad-kids.vercel.app/) | Mobile Developer | Flutter · Dart · Hive | Live preview |
| [Account App](https://account-test-web.vercel.app) | Full-stack | Flutter · Offline-first | Live preview |
| Daily Expenses | Full-stack | Flutter · Laravel | Completed · Private |
| Accounting System | Full-stack | Clean Architecture · PHP · MySQL | Completed · Private |

---

## Ahjezli AI Agent

**[Try the live demo](https://ahjezli-frontend.vercel.app/#/welcome)** · [Backend source](https://github.com/AlhusseinAliAlhaidari/Ahjezli-Agent-Backend)

A reusable, model-agnostic AI agent engine built with LangGraph, FastAPI, and Groq, applied to land-transport booking as a reference implementation.

```mermaid
graph LR
    User[User request] --> Router{Dynamic model router}
    Router -->|Complex| Reasoning[Reasoning model<br/>llama-3.3-70b]
    Router -->|Simple| Fast[Fast model<br/>llama-3.1-8b]
    Reasoning --> Memory[(Async SQLite<br/>persistent memory)]
    Fast --> Memory
    Memory --> Tools[Tool factory]
    Tools --> Telegram[Telegram bot]
    Tools --> Webhook[Webhook API]
    Memory -->|Context overflow| Archive[Session archive]
```

- Responses are generated dynamically from context rather than hardcoded.
- Detects context overflow and archives sessions automatically.
- Uses asynchronous SQLite with WAL mode for concurrent persistent memory.
- Telegram heartbeat keeps the experience responsive during long-running tool execution.
- Includes a one-click deployment script for Ngrok, webhook updates, and Uvicorn startup.

---

## Technical Skills

| Area | Technologies |
|---|---|
| Languages & frameworks | Dart · Flutter · Python · FastAPI · PHP · Laravel · TypeScript · JavaScript |
| AI & machine learning | LangGraph · Groq · RAG · Computer Vision · OpenCV · Prompt Engineering · AI Agents |
| Data & backend | PostgreSQL · SQLite · Supabase · MySQL · REST APIs · Webhooks · Async Processing |
| Saudi integrations | Elm / Yakeen · TGA Wasl · mada · Mora SMS · OTP gateways |
| Architecture | Clean Architecture · SOLID · Repository Pattern · Use Cases · MVC / MVVM · Domain-Driven Design · Offline-first |
| DevOps & tools | Docker · Firebase · AWS · Git · GitHub · Ngrok · Cloudflare |

---

## Education & Certifications

- **Bachelor of Information Technology** — University of Science & Technology, Taiz · 2026
- **3rd Place — First Level**, College of Computer Science & IT · 2022–2023
- **CS50x: Introduction to Computer Science** — Harvard University · 2026<br>10 problem sets and a final project covering C, Python, SQL, algorithms, and data structures · [Verify certificate](https://cs50.harvard.edu/certificates/8c4e2e0f-d751-4a59-a5a1-985cac2fcee6)
- **Web Development Fundamentals** — IBM SkillsBuild · July 2026 · [Verify badge](https://www.credly.com/badges/629c84cb-19fe-4430-a7dc-3e92e7400674/public_url)

---

## GitHub at a Glance

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=AlhusseinAliAlhaidari&show_icons=true&hide_border=true&theme=transparent&rank_icon=github" height="165" alt="GitHub profile statistics">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AlhusseinAliAlhaidari&layout=compact&langs_count=6&hide_border=true&theme=transparent" height="165" alt="Most-used languages in public repositories">
</p>

*Cards reflect public GitHub profile and repository data.*

---

## Contact

Interested in production mobile apps, Saudi compliance integrations, or practical AI agents?

- **Email:** [alhusseinalhaidari@gmail.com](mailto:alhusseinalhaidari@gmail.com)
- **LinkedIn:** [linkedin.com/in/alhusseinalhaidari](https://www.linkedin.com/in/alhusseinalhaidari)
- **Portfolio:** [alhussain-alhaidari.me](https://alhussain-alhaidari.me)
- **Hugging Face:** [alhussainAlhaidari](https://huggingface.co/alhussainAlhaidari)

**Open to:** Full-time roles · Remote contracts · Freelance · GCC time zones (UTC+3)

---

<p align="center"><em>Great software starts with great architecture and evolves with intelligent data.</em></p>
