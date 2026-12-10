<h1 align="center">lawyer112</h1>

<p align="center">
  <strong>Building the execution layer where AI stops chatting and starts closing loops.</strong><br/>
  <sub>Founder @ <a href="https://github.com/XinYao-Labs">XinYao Labs</a> · Local-First Personal OS / Reviewable Agent Workflows / Open Research</sub>
</p>

<p align="center">
  <a href="https://github.com/XinYao-Labs">
    <img alt="Organization: XinYao Labs" src="https://img.shields.io/badge/Org-XinYao%20Labs-b45309?style=flat-square">
  </a>
  <a href="https://github.com/XinYao-Labs/personal-os-wiki">
    <img alt="Flagship: Personal OS + Wiki" src="https://img.shields.io/badge/Flagship-Personal%20OS%20%2B%20Wiki-0f766e?style=flat-square">
  </a>
  <a href="https://github.com/XinYao-Labs/wechat-publisher-gateway-v2">
    <img alt="WeChat Agent Gateway" src="https://img.shields.io/badge/Tool-WeChat%20Publisher%20Gateway-2563eb?style=flat-square">
  </a>
  <a href="https://www.youtube.com/@ZeroEntropyShow">
    <img alt="YouTube Zero Entropy" src="https://img.shields.io/badge/YouTube-Zero%20Entropy-dc2626?style=flat-square&logo=youtube&logoColor=white">
  </a>
  <a href="./PROFILE.zh-CN.md">
    <img alt="中文简介" src="https://img.shields.io/badge/文档-中文完整简介-111827?style=flat-square">
  </a>
</p>

---

### Core Architecture Philosophy

Most AI tools optimize for **generating more text**. My focus is the missing engineering layer **after** generation — explicit task state, verifiable evidence, human/reviewer approval, and durable local memory written back for the next run:

```text
messy input ──▶ local Markdown wiki ──▶ explicit tasks
                     ▲                        │
                     │                        ▼
           knowledge writeback ◀── review ◀── agent execution + evidence
```

---

### Flagship Open-Source Projects (at [XinYao-Labs](https://github.com/XinYao-Labs))

| Project | What It Solves | Stack | Status |
| :--- | :--- | :--- | :--- |
| [**personal-os-wiki**](https://github.com/XinYao-Labs/personal-os-wiki) | **Local-first Personal OS + LLM Markdown Wiki** for AI agents: knowledge graph, task claiming, evidence submission, and reviewable execution loops. | TypeScript · Next.js · SQLite/Prisma · Docker | `v0.2.0` · Active (`v0.3.0` in progress) |
| [**wechat-publisher-gateway-v2**](https://github.com/XinYao-Labs/wechat-publisher-gateway-v2) | **WeChat Official Account publishing gateway** on WeChat CloudRun — zero AppSecret, token refresh, or IP-whitelist maintenance for AI agents & automation pipelines. | Python · Django · Docker · CloudRun | Active · Upgrading with MCP / Skill |
| [**mbti-ai-open-study**](https://github.com/XinYao-Labs/mbti-ai-open-study) | **12-language open interactive study** mapping how different personalities collaborate with and critique AI models. | HTML · JS · GitHub Pages | Live |

---

### Engineering Focus

- **Local-First Agent Systems** — Task claiming protocols, audit trails, context replay, and human-in-the-loop review gates without locking private knowledge in third-party clouds.
- **Knowledge Graphs & LLM Wikis** — Turning scattered notes, transcripts, and research papers into structured Markdown memory that agents can reliably query and update.
- **Creator & Media Automation Pipelines** — Automated visual podcast rendering, word-level subtitle/Foley synchronization, publishing gateways, and code-first publishing toolchains.
- **AI Evaluation & Open Research** — Multi-model adversarial benchmarks, cognitive science & AI philosophy essays, and reproducible evaluation harnesses.

---

### Research & Media

- **Open-Source Lab**: [github.com/XinYao-Labs](https://github.com/XinYao-Labs)
- **Zero Entropy (English Deep-Dive Visual Podcast)**: [youtube.com/@ZeroEntropyShow](https://www.youtube.com/@ZeroEntropyShow)
- **零熵 (中文深度知识频道)**: [youtube.com/@lingshang0](https://www.youtube.com/@lingshang0)
- **中文详细介绍与合作边界**: [`PROFILE.zh-CN.md`](./PROFILE.zh-CN.md)

> Interested in collaborating on local-first AI systems, agent protocols, or open-source tooling? Start a thread in [personal-os-wiki Discussions](https://github.com/XinYao-Labs/personal-os-wiki/discussions) or open an Issue on any repository.
