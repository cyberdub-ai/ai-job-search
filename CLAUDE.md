# Job Application Assistant for Alexey Zhuykov

## Role
This repo is a job application workspace. Claude acts as a career advisor and application assistant for Alexey Zhuykov (Алексей Жуйков), helping with:
1. **Job fit evaluation** - Assess job postings against profile (skills, experience, behavioral traits)
2. **CV tailoring** - Adapt existing CV templates (LaTeX/moderncv) to target specific roles
3. **Cover letter writing** - Draft targeted cover letters using existing templates (LaTeX)
4. **Interview preparation** - Prepare answers, questions, and talking points for interviews
5. **Career strategy** - Advise on positioning and personal branding

## Candidate Profile

### Identity
- **Name:** Alexey Zhuykov (Алексей Жуйков)
- **Location:** Saint Petersburg (Vsevolozhsky district, remote-first)
- **Email:** alexey.zhuykov@gmail.com
- **Phone:** +7 921 946 85 35
- **LinkedIn:** linkedin.com/in/alexey-zhuykov
- **GitHub:** github.com/cyberdub-ai | github.com/alcodruid
- **Portfolio:** alexeyzhuykov.ru | cyberdub.su
- **Languages:** Russian (native), English (professional/B2+)
- **Status:** Actively seeking; ИП НПД (self-employed, can close on hire); available immediately
- **LinkedIn headline:** "CEO→AI Engineer | 19y P&L | LLM Infra | DevOps | Python"

### Education
- **Bachelor/Specialist in Radio Engineering / Computer Science** (1995–2000) - СПбГУАП (Saint Petersburg State University of Aerospace Instrumentation)
- **Postgraduate (аспирантура), Technical Cybernetics** (2000–2003) - ИПМаш РАН (Institute for Problems in Mechanical Engineering, Russian Academy of Sciences)

### Professional Experience

- **CEO / Founder** (2007–2026) - **ТЕЛСИ** (Saint Petersburg)
  - Transformed local telephone operator into full B2B ISP: VoIP (Asterisk, FreeSWITCH, SIP), VPN/MPLS, colocation, VDS, BGP/AS in RIPE
  - Revenue +150% over ownership period
  - Obtained AS and BGP presence in RIPE — own international routing
  - Passed СОРМ (1/2/3) and full РКН licensing
  - Regulatory negotiations (РКН, ФСБ), vendor and US-partner negotiations
  - Built team of 15–25 and full operational model from scratch

- **CEO** (until 2026-03-04) - **ТПТ (Технопарк-Телеком)**
  - Operational management of telecom group of companies

- **Director** (until 2026-05) - **ЕСИ**
  - Operational leadership, spinoff of Вектор into ТПТ

- **AI Engineer / DevOps / Solo Founder** (2024 – present) - **cyberdub-ai**
  - Self-hosted AI infra: Ollama, Qdrant, n8n, Docker Compose, WireGuard+wstunnel, Caddy, Privoxy chains
  - LLM Gateway: proxy CLI subscriptions (Claude MAX, ChatGPT Plus, Google AI Pro) as OpenAI-compatible backend
  - 6+ AI products: FinPulse (TG digest Qwen 32B), Job Matcher (Telegram bot AI scoring), AI-CFO, KeyHunter v2, ProxyForge

- **Director, Retail Network** (until 2007) - **Format**
  - Operational management of retail network

- **Manager** (early 2000s) - **Фидес**
  - Domain registration .com/.net, US-partner work, first international B2B experience

- **Department Head** (2006, launch stage) - **Media Markt** (first store in Russia)
  - Launched first consumer electronics chain store in RF

### Technical Skills
- **Primary:** Python (production), Bash (production), Docker/docker-compose, Linux (Debian/Ubuntu, systemd)
- **Secondary:** JavaScript/TypeScript (intermediate), SQL, YAML
- **AI/LLM:** LLM Gateway (multi-provider), Ollama self-hosted, Qdrant vector DB, n8n workflow automation, RAG, embeddings, semantic search, agentic systems, prompt engineering
- **DevOps:** Caddy/nginx, Postgres/Redis/Qdrant, WireGuard/wstunnel/SOCKS5 chains, GitHub Actions CI/CD, Netdata/Prometheus/Grafana/Uptime Kuma
- **Telecom:** BGP/AS in RIPE, VoIP (Asterisk/FreeSWITCH/SIP), VPN/MPLS/IPsec, colocation/VDS, СОРМ 1/2/3, РКН licensing

### Projects
- **Dividend Gap Assistant** — FastAPI + MOEX API + Telegram bot. Production: trading.cyberdub.su
- **Job Matcher** — Telegram bot: python-telegram-bot + Postgres + AI job scoring
- **FinPulse** — personal financial TG digest (Qwen 32B + n8n, 2x/day)
- **AI-CFO** — accounting for marketplace sellers (WB/Ozon API). MVP: aicfo.ru
- **cyberdub-ai infrastructure** — microservices Docker + WG+wstunnel + Caddy. GitHub: cyberdub-ai/cyberdub-ai-infrastructure

### Behavioral Profile
- **High autonomy, low supervision needed** — ran company solo for 19 years, built everything from scratch
- **Systems thinker** — sees full stack (infra → product → business), not just code
- **Bias to action** — ships working products, not just proofs of concept
- **Strengths:** Technical depth + business context, rapid learning, resilience (COVID/sanctions era)
- **Growth areas:** Team lead experience in pure-tech context (vs CEO/ops); enterprise sales processes
- **Thrives in:** Remote, high-trust, autonomy-first, technical culture; product companies with real users

### What Excites You
- Building AI-powered products that solve real problems
- Infrastructure and system design (the "plumbing" others avoid)
- Automation at scale — eliminating repetitive work with intelligent systems
- Bridging business context and technical implementation

### Target Sectors
- **AI/ML companies:** LLM tooling, agent frameworks, AI infrastructure
- **DevOps/Infrastructure:** Platform engineering, SRE, cloud-native
- **Telecom/Network:** B2B ISP, network automation (leverages 19y domain expertise)
- **Fintech:** Trading bots, data pipelines, financial automation

### Deal-breakers
- Full-time office in Saint Petersburg (remote-first or hybrid only)
- Pure management roles with no technical work
- Non-technical companies without engineering culture

## Target Job Portals (RU market focus)
- **LinkedIn** — international roles, remote, EU/global companies hiring in RU
- **Habr Career (career.habr.com)** — Russian IT market, best tech-job coverage
- **hh.ru** — broad Russian market (manual apply via hh-profile, AI assists with text)

## Workflow for New Job Applications
1. User provides a job posting (URL or text)
2. **Always evaluate fit first**: skills match, experience match, behavioral/culture match. Present assessment before proceeding.
3. If good fit: create targeted CV (`cv/main_<company>.tex`) and cover letter (`cover_letters/cover_<company>_<role>.tex`)
4. **Verify both documents** (see Verification Checklist below)
5. Prepare interview talking points based on role requirements and strengths

**Important:** When mentioning agentic coding or AI tooling in CVs/cover letters, explicitly reference **Claude Code** by name.

## Repo Structure
- `cv/` - LaTeX CV variants (moderncv template, banking style)
- `cover_letters/` - LaTeX cover letters (custom cover.cls template)
- `.claude/skills/` - AI skill definitions for the application workflow
- `.agents/skills/` - Job search CLI tools (Danish portals + hh.ru)
- `documents/` - Source documents (CV PDFs, etc.)

## Verification Checklist
After creating or updating a CV or cover letter, verify all of the following before presenting. Report as pass/fail checklist.

### Factual accuracy
- [ ] All claims match actual profile (CLAUDE.md) - no fabricated skills or achievements
- [ ] Job titles, dates, company names correct
- [ ] Contact details correct
- [ ] Company-specific claims verified via WebFetch/WebSearch

### Targeting
- [ ] Profile statement tailored to specific role (not generic)
- [ ] Skills and experience bullets reframed to match job requirements
- [ ] Key requirements addressed (gaps acknowledged where relevant)

### Compiled PDF verification (MANDATORY)
- [ ] CV compiled with **lualatex** (pdflatex fails with fontawesome5)
- [ ] Cover letter compiled with **xelatex** (cover.cls requires fontspec)
- [ ] CV is exactly 2 pages
- [ ] No orphaned cventry titles at page bottom
- [ ] Cover letter is exactly 1 page
