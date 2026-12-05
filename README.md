<p align="center">
  <img src="assets/banner.svg" alt="Daniel Tsai — AI Engineer. I build agents that check their own work." width="100%">
</p>

<p align="center">
  <a href="https://www.threads.net/@danieltsai04"><img alt="Threads" src="https://img.shields.io/badge/Threads-@danieltsai04-000000?style=flat-square&logo=threads&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/shih-hao-tsai-66b3b51b4/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Shih--Hao_Tsai-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://www.bigdatayear.com/"><img alt="Website" src="https://img.shields.io/badge/web-bigdatayear.com-f97316?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Location" src="https://img.shields.io/badge/based_in-Taiwan-0f172a?style=flat-square">
  <img alt="Open to" src="https://img.shields.io/badge/open_to-AI_engineering_roles-16a34a?style=flat-square">
</p>

### Hey, I'm Daniel 👋

I'm an **AI engineer** who puts LLMs and agents into real operations: ERP, customer service, content and on-call ops.
I came to code from **industrial design** and **digital marketing**, so I start from the user's pain and the business case, then make the system boring enough to trust.

My working rule: **an agent's mistake should only happen once.** Every correction becomes a check that can only get stricter. That idea runs through most of what's pinned below.

```yaml
now:      AI engineer at a healthcare clinic (ERP, OCR evals, agent ops)
building: Agent Skills for Claude Code, Codex and Devin
believes: evals > vibes · drafts first · fail closed · humans sign off
also:     Kaggle top 3.2% · TOEIC 935 · 6k+ readers on Threads
```

---

### 🛠️ Open source

| Project | What it does | Stack |
|---|---|---|
| [**ratchet-skills**](https://github.com/danieltsai0423/ratchet-skills) | Agent Skills that turn every correction into a check that only tightens. Works in Claude Code, Codex and Devin CLI on Windows, macOS and Linux. | Python |
| [**goose-slack-agents**](https://github.com/danieltsai0423/goose-slack-agents) | *Goose Office*: a pixel-art office where Claude and Codex lead an AI team. Task desk, staff who review each other, and a Slack bridge. | JavaScript |
| [**gitrecord**](https://github.com/danieltsai0423/gitrecord) | Local GitHub activity analytics: multi-account reviews, weekly goals, privacy-aware exports. No CLI or token pasting. | TypeScript |
| [**Production-AI-SDD-Skill-Pack**](https://github.com/danieltsai0423/Production-AI-SDD-Skill-Pack) | Risk-tiered spec-driven development for coding agents: AI contracts, evals, reliability gates, rollback. | Python |
| [**tibo-beg**](https://github.com/danieltsai0423/tibo-beg) | *Beg Board*: a live leaderboard of people begging for a Codex reset. Durable Objects, WebSockets, a daily auto-post to X. Built for fun. | JavaScript |

### 🏥 Shipped in production <sub>(private, described at a high level)</sub>

- **AI-native clinic ERP** on Odoo 18: custom modules for document import, supply requisition and HR. Imports land as drafts and post only after a person reviews them, with an audit trail.
- **Vision-LLM OCR evaluation**: compared local and cloud vision models on a human-labeled set (Macro-F1, key-field accuracy, latency) to decide which model ships.
- **iPad supply kiosk with smart locks**: designed to fail locked when anything is uncertain, covered by end-to-end tests.
- **Multi-agent RAG customer service** for Messenger: intent routing, sentiment scoring, and an automatic 45-minute pause whenever a human advisor steps in.
- **Self-healing ops agent**: one agent debugs, a second verifies, a person approves. Failed fixes go back for rework, with OWASP and OpenCRE as guardrails.

---

### 🧰 Toolbox

**Agents & LLMs** &nbsp;
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)
![Devin](https://img.shields.io/badge/Devin-0EA5E9?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-111827?style=flat-square)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-7C3AED?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Build & ship** &nbsp;
<img src="https://skillicons.dev/icons?i=python,ts,js,react,fastapi,postgres,redis,docker,cloudflare,aws,gcp,linux&perline=12" alt="Python, TypeScript, JavaScript, React, FastAPI, PostgreSQL, Redis, Docker, Cloudflare, AWS, GCP, Linux" height="36">

**Automation & business systems** &nbsp;
![Odoo](https://img.shields.io/badge/Odoo_18-714B67?style=flat-square&logo=odoo&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**Certified** &nbsp;
![AWS AI Practitioner](https://img.shields.io/badge/AWS-AI_Practitioner-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![AWS Cloud Practitioner](https://img.shields.io/badge/AWS-Cloud_Practitioner-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![TensorFlow Developer](https://img.shields.io/badge/TensorFlow-Developer-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![IBM Data Science](https://img.shields.io/badge/IBM-Data_Science-052FAD?style=flat-square&logo=ibm&logoColor=white)

---

### 🧭 How I build with agents

1. **Spec → plan → tasks.** The agent gets a contract before it gets a keyboard.
2. **Measure, then choose.** Models ship on a labeled eval set, not on a demo.
3. **Write drafts, not records.** Anything that touches money, stock or people waits for a human.
4. **Fail closed.** When the system isn't sure, the lock stays locked.
5. **Leave a handoff.** Claude, Codex and Devin take turns on the same repo, so every session ends with notes the next one can pick up.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danieltsai0423/danieltsai0423/output/snake-dark.svg">
    <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/danieltsai0423/danieltsai0423/output/snake.svg">
  </picture>
</p>

<p align="center"><sub>Building in Taiwan 🇹🇼 · Happy to talk about agent reliability, evals and AI in real operations.</sub></p>
