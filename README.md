<div align="center">

<img src="https://github.com/user-attachments/assets/4d6035e9-569d-4f9c-9567-8a3516e6709a" width="100%" alt="ULTRON AI Assistant Banner"/>

<br/>

# U L T R O N

### PERSONAL AI ASSISTANT

**Beyond Conversation. Into Action.**

An evolving, modular, multi-agent AI assistant inspired by J.A.R.V.I.S.

<br/>

[![Project](https://img.shields.io/badge/Project-ULTRON-8A2BE2?style=for-the-badge)](#)
[![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent-6C63FF?style=for-the-badge)](#architecture)
[![Automation](https://img.shields.io/badge/Automation-n8n-orange?style=for-the-badge&logo=n8n)](#technology-stack)
[![Platform](https://img.shields.io/badge/Platform-Ubuntu-E95420?style=for-the-badge&logo=ubuntu)](#technology-stack)
[![Status](https://img.shields.io/badge/Status-Active%20Development-00C853?style=for-the-badge)](#development-status)

<br/>

**AI ORCHESTRATION · AUTOMATION · WEB RESEARCH · MEMORY · SYSTEM CONTROL**

</div>

---

# ◈ 01 — INTRODUCTION

> What if your AI assistant could do more than answer questions?

**ULTRON** is a personal AI assistant designed to combine conversational intelligence with real-world digital operations.

Rather than functioning as a conventional chatbot, ULTRON uses a central AI orchestrator connected to specialized agents. Each agent is responsible for a particular domain, allowing the system to understand natural-language instructions, delegate tasks, interact with external services and execute operations.

Inspired by the concept of J.A.R.V.I.S., the project explores the possibilities of building an intelligent assistant that can interact with the digital environment rather than simply describe it.

### Core Vision

- Understand natural-language instructions.
- Determine the appropriate tools for each task.
- Delegate complex requests to specialized agents.
- Interact with websites and external services.
- Manage information through persistent memory.
- Execute supported operations on a local Linux environment.
- Expand its capabilities through additional integrations.

**ULTRON is an ongoing engineering project exploring agentic AI, intelligent automation and human-computer interaction.**

---

# ◈ 02 — SYSTEM ARCHITECTURE

ULTRON follows a modular multi-agent architecture.

At its center is the **Main AI Orchestrator**, responsible for understanding requests, determining the user's intention and coordinating specialized agents.

<div align="center">

### THE ULTRON ECOSYSTEM

</div>

```mermaid
flowchart TB
    USER(["USER"])
    CHAT["CHAT INTERFACE"]
    CORE["ULTRON<br/>MAIN AI ORCHESTRATOR"]

    USER --> CHAT
    CHAT --> CORE

    CORE --> SEARCH["SEARCH AGENT"]
    CORE --> EMAIL["EMAIL AGENT"]
    CORE --> MEMORY["MEMORY AGENT"]
    CORE --> SYSTEM["SYSTEM AGENT"]

    SEARCH --> WEB["TAVILY + PLAYWRIGHT"]
    EMAIL --> GMAIL["GMAIL"]
    MEMORY --> SHEETS["GOOGLE SHEETS"]
    SYSTEM --> SSH["SSH / SYSTEM WORKFLOW"]
    SSH --> UBUNTU["UBUNTU ENVIRONMENT"]

    style CORE fill:#241044,stroke:#a855f7,color:#fff
    style USER fill:#171717,stroke:#777,color:#fff
    style CHAT fill:#171717,stroke:#777,color:#fff
    style SEARCH fill:#19152b,stroke:#8b5cf6,color:#fff
    style EMAIL fill:#19152b,stroke:#8b5cf6,color:#fff
    style MEMORY fill:#19152b,stroke:#8b5cf6,color:#fff
    style SYSTEM fill:#19152b,stroke:#8b5cf6,color:#fff
```

*Conceptual architecture: specialist agents are connected to the main orchestrator as tools. The System Agent invokes a separate n8n workflow.*

### Architecture Components

| Component | Responsibility |
|:---|:---|
| **Main Orchestrator** | Understanding, planning and task delegation |
| **Search Agent** | Internet research and browser interaction |
| **Email Agent** | Gmail communication and management |
| **Memory Agent** | Temporary and long-term information storage |
| **System Agent** | Ubuntu terminal operations and diagnostics |

---

# ◈ 03 — SPECIALIZED AGENTS

Each agent has a defined responsibility and dedicated tools.

### 01. SEARCH AGENT

**Intelligence meets browser interaction.**

The Search Agent handles online research and website interaction.

**Integrated technologies:**
- Tavily
- Playwright
- Model Context Protocol (MCP)

**Capabilities:**
- Internet searches and information retrieval.
- Technical research and documentation lookup.
- Website navigation.
- Clicking buttons and links.
- Searching within websites.
- Filling website forms.
- Reading webpage content.
- Managing browser tabs.
- Playing supported online media.

Tavily provides web search, while Playwright enables browser interaction through MCP.

---

### 02. EMAIL AGENT

**Communication, automated.**

The Email Agent connects ULTRON to Gmail and handles email-related tasks.

**Capabilities:**
- Retrieve emails.
- Read individual messages.
- Search and analyze conversations.
- Send emails.
- Reply to messages.
- Perform supported email management operations.

The agent is designed to respect user authorization, particularly when sending messages.

---

### 03. MEMORY AGENT

**Context that survives conversations.**

The Memory Agent uses Google Sheets to provide persistent information storage.

ULTRON separates memory into two categories:

| TEMP_MEMORY | LONG_TERM_MEMORY |
|:---|:---|
| Current tasks | Important projects |
| Recent requests | User preferences |
| Actions performed | Technical decisions |
| Results and errors | Research summaries |
| Pending work | Long-term goals |

**Temporary Memory**

Stores relevant information from ongoing interactions to maintain context and track progress.

**Long-Term Memory**

Preserves useful information that remains relevant across conversations.

The objective is to maintain meaningful context without unnecessarily storing every interaction.

---

### 04. SYSTEM AGENT

**Direct interaction with the operating environment.**

The System Agent connects ULTRON to the local Ubuntu environment through a dedicated n8n workflow and SSH execution.

**Capabilities:**
- Execute terminal commands.
- Check system resources.
- Monitor processes.
- Diagnose system errors.
- Inspect Docker services.
- Manage local files.
- Configure Linux services.
- Troubleshoot networking.
- Perform supported system administration operations.

**Current limitation:** The System Agent provides terminal and system interaction, not complete graphical desktop control. Advanced GUI interaction remains a development goal.

---

# ◈ 04 — TECHNOLOGY STACK

ULTRON combines workflow automation, AI orchestration, browser automation and external integrations.

| Technology | Role |
|:---|:---|
| ![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white) | Workflow automation and orchestration |
| LangChain | Agent architecture and tool integration |
| OpenRouter | Language model access |
| Tavily | Web research |
| Playwright | Browser automation |
| MCP | Browser tool communication |
| Gmail | Email integration |
| Google Sheets | Persistent memory |
| Docker | Container infrastructure |
| Ubuntu Linux | Operating environment |
| SSH | System command execution |

---

# ◈ 05 — PROJECT STRUCTURE

```text
ULTRON-Personal-AI-Assistant/
│
├── README.md
│
├── workflow/
│   ├── ultron.json
│   └── system-workflow.json
│
├── documentation/
│   ├── architecture.md
│   ├── installation.md
│   └── agents.md
│
├── screenshots/
│   └── workflow.png
│
├── LICENSE
└── .gitignore
```

| Directory / File | Description |
|:---|:---|
| `workflow/` | Exported n8n workflows |
| `documentation/` | Technical documentation |
| `screenshots/` | Workflow screenshots |
| `README.md` | Main project documentation |
| `LICENSE` | Project licensing |
| `.gitignore` | Files excluded from Git |

### Documentation

- [Architecture](documentation/architecture.md) — system design and component interactions.
- [Installation](documentation/installation.md) — deployment and integration setup.
- [Agents](documentation/agents.md) — responsibilities and tools for all five components.

---

# ◈ 06 — INSTALLATION

ULTRON is built around n8n and requires several external integrations.

### Requirements

- Ubuntu Linux or another supported operating system.
- Docker and Docker Compose.
- n8n.
- OpenRouter API access.
- Tavily API access.
- Google account access for Gmail and Google Sheets.
- Playwright MCP server.
- SSH access to the environment used by the System Agent.

### Setup Overview

**01 — Infrastructure**

Install Docker and deploy n8n.

**02 — Import Workflows**

Import:

```text
workflow/ultron.json
workflow/system-workflow.json
```

**03 — Configure AI**

Configure OpenRouter credentials and language model nodes.

**04 — Configure Search**

Connect Tavily and configure the Playwright MCP server.

**05 — Configure Integrations**

Set up Gmail and Google Sheets credentials.

**06 — Configure System Access**

Configure SSH connectivity for the System Agent.

**07 — Test**

Test each specialist agent independently, then test the main orchestrator with combined requests.

> The exported workflows are not a complete ready-to-use installation. Credentials, service endpoints and environment-specific settings must be configured separately.

For detailed instructions, see [`documentation/installation.md`](documentation/installation.md).

---

# ◈ 07 — DESIGN PRINCIPLES

| Principle | Objective |
|:---|:---|
| **Modularity** | Independent specialist agents with defined responsibilities. |
| **Natural Language** | Interact through ordinary instructions. |
| **Intelligent Delegation** | Select the appropriate agent for each task. |
| **Verification** | Verify important operations before reporting success. |
| **Persistent Memory** | Preserve useful context across conversations. |
| **Privacy & Control** | Protect credentials and respect authorization. |
| **Scalability** | Support additional tools and integrations. |

---

# ◈ 08 — DEVELOPMENT ROADMAP

ULTRON is continuously evolving.

### IMPLEMENTED

- [x] Main AI orchestrator.
- [x] Multi-agent architecture.
- [x] Gmail integration.
- [x] Tavily web search.
- [x] Playwright browser integration.
- [x] MCP communication.
- [x] Ubuntu system integration through a separate workflow.
- [x] Google Sheets memory integration.

### IN DEVELOPMENT / PLANNED

- [ ] Advanced memory retrieval and management.
- [ ] Improved asynchronous background memory operations.
- [ ] More reliable voice interaction.
- [ ] Advanced desktop and graphical interface control.
- [ ] Additional specialist agents.
- [ ] Dynamic tool integration.
- [ ] More advanced multi-step task planning.
- [ ] Greater independence from n8n infrastructure.

*Roadmap items represent development goals and may change as the project evolves.*

---

# ◈ 09 — DEVELOPMENT STATUS

**ULTRON IS ACTIVELY EVOLVING.**

The current implementation demonstrates how multiple AI agents can coordinate through a central orchestrator to perform tasks using external tools and services.

Current development focuses on:

- Improving agent reliability.
- Strengthening memory management.
- Improving coordination between agents.
- Expanding system interaction.
- Developing more natural user interaction.

The long-term objective is to move towards a more independent, self-hosted AI assistant ecosystem capable of executing increasingly complex digital tasks.

---

# ◈ 10 — SECURITY

Security is an important part of developing an assistant with access to external accounts and system operations.

Before deploying or publishing ULTRON:

- Never commit API keys or passwords.
- Never publish private credential exports.
- Remove personal information from workflow exports.
- Replace private IDs and infrastructure-specific endpoints with placeholders.
- Restrict SSH permissions.
- Protect Gmail and Google Sheets access.
- Review tools capable of deleting or modifying information.
- Require appropriate authorization for sensitive operations.

**Never upload `.env` files, API keys, SSH private keys or private credential data to this repository.**

---

# ◈ 11 — CONTRIBUTING

ULTRON is currently developed as a personal AI assistant project.

Suggestions, technical discussions and improvements are welcome.

Potential contribution areas:

- New specialist agents.
- Workflow improvements.
- Architecture enhancements.
- Bug reports.
- New integrations.
- Documentation improvements.

---

# ◈ 12 — THE VISION

The goal is not simply to build another chatbot.

The goal is to explore how an AI assistant can understand instructions, reason about tasks, coordinate specialized agents, use digital tools and interact with its computing environment.

From research and communication to automation and system management, ULTRON represents an ongoing journey towards a more capable personal AI ecosystem.

<div align="center">

<br/>

# U L T R O N

### ONE ASSISTANT. MULTIPLE AGENTS. AN EXPANDING ECOSYSTEM.

<br/>

**Beyond Conversation. Into Action.**

<br/>

*Built through experimentation, integration and continuous development.*

</div>
