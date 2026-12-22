# ULTRON — Personal AI Assistant


<img width="1555" height="581" alt="Screenshot From 2026-12-22 14-04-53" src="https://github.com/user-attachments/assets/4d6035e9-569d-4f9c-9567-8a3516e6709a" />


&#x20; \<strong>A modular, multi-agent personal AI assistant inspired by J.A.R.V.I.S.\</strong>
\</p>

\<p align="center">
&#x20; AI Orchestration • Automation • Web Research • Browser Interaction • Persistent Memory • System Control
\</p>

---

## Overview

**ULTRON** is an evolving personal AI assistant designed to go beyond traditional chatbots by combining conversational AI, intelligent automation, browser interaction, persistent memory and computer system operations into one modular ecosystem.

Inspired by the concept of J.A.R.V.I.S., ULTRON uses a central AI orchestrator connected to specialized agents. Instead of relying on one AI model to handle every task, it identifies the user's intention and delegates work to the appropriate agent.

The goal is to create an assistant that can understand natural-language instructions, plan tasks, use external tools, execute actions and report verified results.

The project is currently built around **n8n**, with integrations including LangChain, OpenRouter, Gmail, Tavily, Playwright, Google Sheets and Ubuntu.

> ULTRON is an active development project. Its architecture and capabilities are continuously evolving.

---

## Architecture

ULTRON follows a multi-agent architecture.

A central AI agent acts as the main orchestrator. It receives user requests, determines what needs to be done and decides whether to answer directly or delegate the task.

```text
                         USER
                           |
                           v
                    CHAT INTERFACE
                           |
                           v
                 MAIN AI ORCHESTRATOR
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
     SEARCH AGENT      EMAIL AGENT      MEMORY AGENT
          |
          |
          +----------------+
                           |
                           v
                     SYSTEM AGENT
                           |
                           v
                   UBUNTU ENVIRONMENT
```

The diagram is conceptual: the specialist agents are connected to the main orchestrator as tools, and the System Agent invokes a separate n8n workflow.

### Core Components

| Component            | Responsibility                                            |
| -------------------- | --------------------------------------------------------- |
| Main AI Orchestrator | Understands requests, plans tasks and coordinates agents. |
| Search Agent         | Internet research and browser interaction.                |
| Email Agent          | Gmail operations and email analysis.                      |
| Memory Agent         | Temporary and long-term information storage.              |
| System Agent         | Ubuntu terminal operations and system diagnostics.        |

---

## Specialized Agents

### 1. Search Agent

The Search Agent handles internet research and browser-based tasks.

**Technologies:**

- Tavily
- Playwright
- Model Context Protocol (MCP)

**Capabilities include:**

- Searching the internet.
- Researching technical documentation and information.
- Opening and navigating websites.
- Interacting with webpage elements.
- Clicking buttons and links.
- Searching within websites.
- Filling website forms.
- Reading webpage content.
- Managing browser tabs.
- Playing online media when supported.

Tavily is used for web search, while Playwright provides browser interaction through an MCP connection.

### 2. Email Agent

The Email Agent connects ULTRON to Gmail and handles email-related operations.

**Capabilities include:**

- Retrieving emails.
- Reading individual messages.
- Searching and analyzing email conversations.
- Sending emails.
- Replying to messages.
- Managing email operations through Gmail tools.

The agent is designed to follow user authorization requirements, particularly before sending messages.

### 3. Memory Agent

The Memory Agent provides persistent memory using Google Sheets.

ULTRON separates memory into two main categories:

**Temporary Memory — `TEMP_MEMORY`**

Stores relevant information from ongoing interactions, including:

- Current tasks.
- Important user requests.
- Actions performed.
- Results and errors.
- Technical context.
- Decisions and pending work.

**Long-Term Memory — `LONG_TERM_MEMORY`**

Designed to preserve information that remains useful across conversations, including:

- Important project information.
- User preferences.
- Technical decisions.
- Research summaries.
- Long-term goals.
- Ongoing projects.

The objective is to preserve useful context without unnecessarily storing every interaction.

### 4. System Agent

The System Agent connects ULTRON to the local Ubuntu environment through a dedicated n8n workflow and SSH execution.

**Capabilities include:**

- Executing terminal commands.
- Checking system resources.
- Monitoring processes.
- Diagnosing system errors.
- Checking Docker services.
- Managing local files.
- Configuring Linux services.
- Troubleshooting networking.
- Performing supported system administration tasks.

The System Agent is intended for terminal and system operations, not ordinary browser navigation.

**Important:** Terminal access should not be confused with full graphical desktop control. Advanced GUI interaction remains a development goal.

---

## Technology Stack

| Technology                   | Purpose                                     |
| ---------------------------- | ------------------------------------------- |
| n8n                          | Workflow automation and agent orchestration |
| LangChain                    | AI agent architecture and tool integration  |
| OpenRouter                   | Language model access                       |
| Tavily                       | Web search and research                     |
| Playwright                   | Browser automation                          |
| Model Context Protocol (MCP) | Browser tool communication                  |
| Gmail API / n8n Gmail nodes  | Email integration                           |
| Google Sheets                | Persistent memory storage                   |
| Docker                       | Containerized infrastructure                |
| Ubuntu Linux                 | Local operating environment                 |
| SSH                          | System command execution                    |

---

## Repository Structure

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

### Directory Explanation

- `workflow/` — Exported n8n workflows.
- `documentation/` — Architecture, installation and agent documentation.
- `screenshots/` — Visual references of the workflow.
- `README.md` — Main project documentation.

---

## Installation and Setup

ULTRON is built using n8n and external integrations. A working installation requires configuring the relevant services and credentials.

### Requirements

- Ubuntu Linux or another supported operating system.
- Docker and Docker Compose.
- n8n.
- An OpenRouter API key.
- A Tavily API key.
- Google account access for Gmail and Google Sheets integrations.
- Playwright MCP configured for browser interaction.
- SSH access to the environment used by the System Agent.

### Basic Setup

1. Install and configure Docker.
2. Deploy n8n.
3. Import the main workflow from `workflow/ultron.json`.
4. Import the system workflow from `workflow/system-workflow.json`.
5. Configure the required credentials and integrations.
6. Configure the OpenRouter language models.
7. Configure Tavily search.
8. Set up the Playwright MCP server and connect it to n8n.
9. Configure Gmail and Google Sheets.
10. Configure SSH access for the System Agent.
11. Test each specialist agent independently.
12. Test the main orchestrator with combined tasks.

**Important:** The workflow exports do not contain a complete ready-to-use installation. Credentials, service endpoints and environment-specific settings must be configured by the person installing ULTRON.

Detailed instructions will be maintained in [`documentation/installation.md`](documentation/installation.md).

---

## Design Principles

ULTRON is being developed around several principles:

**1. Modular Architecture**

Each specialist agent has a defined responsibility, making it easier to maintain, test and expand the system.

**2. Natural-Language Interaction**

Users should be able to describe the desired outcome instead of manually selecting workflows and tools.

**3. Intelligent Delegation**

The main orchestrator should choose the appropriate agent based on the task.

**4. Verification**

ULTRON should verify important operations before reporting that they were successful.

**5. Persistent Memory**

Useful information should remain available across conversations without unnecessarily storing everything.

**6. Privacy and Control**

Credentials and sensitive information should remain protected. Actions involving external accounts and system operations should respect user authorization.

**7. Continuous Development**

The architecture is designed to support additional tools, integrations and capabilities over time.

---

## Roadmap

ULTRON is an ongoing project. The following are development goals, not claims that every feature is already implemented.

- [x] Main AI orchestrator.
- [x] Multi-agent architecture.
- [x] Gmail integration.
- [x] Web search integration.
- [x] Playwright browser integration.
- [x] Ubuntu system integration through a separate workflow.
- [x] Google Sheets memory integration.
- [ ] More advanced memory retrieval and management.
- [ ] Improved asynchronous background memory operations.
- [ ] More reliable voice interaction.
- [ ] Advanced desktop and graphical interface control.
- [ ] More integrations and specialist agents.
- [ ] Dynamic tool integration.
- [ ] More advanced multi-step task planning.
- [ ] Greater independence from the n8n infrastructure.

---

## Current Development Status

ULTRON is an experimental, actively evolving project.

The current implementation demonstrates how multiple AI agents can work together through a central orchestrator to perform different tasks using external tools and services.

Development is focused on improving reliability, memory management, agent coordination, system interaction and the overall user experience.

The long-term objective is to move towards a more independent, self-hosted AI assistant ecosystem that can plan and execute increasingly complex digital tasks.

---

## Security

Before deploying or publishing ULTRON:

- Never commit API keys or passwords.
- Never publish private credentials or credential exports.
- Remove personal information from workflow exports.
- Replace private IDs and infrastructure-specific endpoints with placeholders.
- Review SSH permissions and restrict access where possible.
- Protect Gmail and Google Sheets access.
- Review tools capable of deleting or modifying information.
- Require appropriate authorization for sensitive operations.

**Never upload your real `.env` files, API keys, SSH private keys or private credential data to this repository.**

---

## Contributing

ULTRON is currently developed as a personal AI assistant project.

Suggestions, ideas, improvements and technical discussions are welcome.

If you want to contribute, you can:

- Suggest new specialist agents.
- Improve existing workflows.
- Propose architecture improvements.
- Report bugs.
- Suggest integrations.
- Improve documentation.

---

## Vision

The long-term vision of ULTRON is to develop a personal AI assistant capable of understanding complex instructions, reasoning about tasks, using digital tools and interacting with the user's computing environment.

Rather than being limited to answering questions, ULTRON aims to become an intelligent system that can assist with research, communication, automation, system management and everyday digital activities.

**One assistant. Multiple agents. An expanding ecosystem.**

---

\<p align="center">
&#x20; \<strong>ULTRON — The journey towards a more capable personal AI assistant.\</strong>
\</p>
