# ULTRON — System Architecture

<div align="center">

### UNDERSTANDING. ORCHESTRATION. EXECUTION.

**Technical Architecture and System Design**

</div>

---

## 1. Introduction

ULTRON is a modular, multi-agent personal AI assistant designed to combine conversational AI with external tools, automation and operating-system interaction.

The system is built around a central AI orchestrator that receives natural-language instructions and delegates tasks to specialized agents.

Instead of assigning every responsibility to a single agent, ULTRON separates its capabilities into independent components. This makes the system easier to maintain, test and expand.

### Architectural Objectives

- Provide a single conversational interface.
- Understand natural-language requests.
- Identify the appropriate agent for each task.
- Integrate external services and APIs.
- Maintain useful information across conversations.
- Execute supported operations in a Linux environment.
- Allow additional agents and tools to be integrated over time.

---

## 2. High-Level Architecture

ULTRON uses n8n as its primary workflow automation and orchestration platform.

The main workflow contains the conversational interface, AI orchestrator and specialist agent connections. The System Agent invokes a separate workflow for operating-system operations.

```mermaid
flowchart TB
    U(["USER"])
    C["CHAT INTERFACE"]
    O["MAIN AI ORCHESTRATOR"]

    U --> C
    C --> O

    O --> S["SEARCH AGENT"]
    O --> E["EMAIL AGENT"]
    O --> M["MEMORY AGENT"]
    O --> Y["SYSTEM AGENT"]

    S --> T["TAVILY"]
    S --> P["PLAYWRIGHT MCP"]

    E --> G["GMAIL"]

    M --> TEMP["TEMP_MEMORY"]
    M --> LONG["LONG_TERM_MEMORY"]

    TEMP --> GS["GOOGLE SHEETS"]
    LONG --> GS

    Y --> WF["ULTRON_SYSTEM WORKFLOW"]
    WF --> SSH["SSH EXECUTION"]
    SSH --> OS["UBUNTU ENVIRONMENT"]

    style O fill:#29134b,stroke:#a855f7,color:#fff
    style S fill:#211638,stroke:#8b5cf6,color:#fff
    style E fill:#211638,stroke:#8b5cf6,color:#fff
    style M fill:#211638,stroke:#8b5cf6,color:#fff
    style Y fill:#211638,stroke:#8b5cf6,color:#fff
```

The diagram represents the logical architecture. Individual integrations require their own credentials and configuration.

---

## 3. Main AI Orchestrator

The Main AI Orchestrator is the central decision-making component of ULTRON.

It receives messages through the n8n Chat Trigger and uses an AI model through OpenRouter.

Its responsibilities include:

1. Receive the user's request.
2. Understand the request and its intended outcome.
3. Determine whether the task requires a specialist agent.
4. Select the appropriate agent.
5. Provide the necessary context to that agent.
6. Receive the agent's result.
7. Formulate a response for the user.

### Task Classification

The orchestrator distinguishes between different types of requests.

| Request Type | Intended Handling |
|:---|:---|
| General conversation | Main AI Orchestrator |
| Internet research | Search Agent |
| Browser interaction | Search Agent |
| Email operations | Email Agent |
| Memory operations | Memory Agent |
| Linux system operations | System Agent |

The orchestrator is designed to delegate tasks rather than independently perform every operation.

---

## 4. Specialist Agents

### 4.1 Search Agent

**Purpose:** Internet research and browser interaction.

The Search Agent combines search capabilities with browser automation.

**Technologies:**
- Tavily
- Playwright
- Model Context Protocol (MCP)

**Responsibilities:**
- Search the internet.
- Retrieve relevant information.
- Research technical topics.
- Navigate websites.
- Interact with webpage elements.
- Click links and buttons.
- Fill website forms.
- Read webpage content.
- Manage browser tabs.

**Integration Flow:**

```mermaid
flowchart LR
    O["Main Orchestrator"]
    A["Search Agent"]
    T["Tavily Search"]
    P["Playwright MCP"]
    R["Research Result"]

    O --> A
    A --> T
    A --> P
    T --> R
    P --> R
    R --> O
```

Tavily is used for internet search, while Playwright provides browser interaction through an MCP connection.

The Search Agent is responsible for web and browser operations, not local operating-system administration.

### 4.2 Email Agent

**Purpose:** Gmail communication and email management.

The Email Agent connects ULTRON to Gmail through n8n Gmail integrations.

**Responsibilities:**
- Retrieve emails.
- Read individual messages.
- Search email conversations.
- Analyze message content.
- Send emails.
- Reply to existing messages.
- Perform supported email management operations.

The agent uses dedicated Gmail operations. Its available actions depend on the configured credentials and workflow tools.

**Security consideration:** Sending or modifying messages should respect the user's authorization.

### 4.3 Memory Agent

**Purpose:** Persistent information management.

The Memory Agent uses Google Sheets as an external storage system.

Memory is divided into two logical categories.

#### Temporary Memory — `TEMP_MEMORY`

Stores relevant information from ongoing interactions.

Examples:

- Current tasks.
- Important requests.
- Recent actions.
- Results and errors.
- Technical context.
- Pending work.

#### Long-Term Memory — `LONG_TERM_MEMORY`

Designed to preserve useful information across conversations.

Examples:

- Important projects.
- User preferences.
- Technical decisions.
- Research summaries.
- Long-term goals.
- Ongoing development activities.

**Memory design principle:**

ULTRON aims to preserve useful information rather than unnecessarily storing every message.

The memory workflow and its configured Google Sheets structure determine how records are created, retrieved and updated.

### 4.4 System Agent

**Purpose:** Local operating-system interaction.

The System Agent connects ULTRON to a Linux environment through a separate n8n workflow and SSH execution.

The main workflow delegates system requests to the `ULTRON_SYSTEM` workflow.

**Responsibilities:**
- Execute terminal commands.
- Inspect system resources.
- Monitor processes.
- Check Docker services.
- Diagnose system errors.
- Manage supported local files.
- Inspect network configuration.
- Perform supported Linux administration tasks.

**Integration Flow:**

```mermaid
flowchart LR
    O["Main Orchestrator"]
    A["System Agent"]
    W["ULTRON_SYSTEM"]
    SSH["SSH"]
    L["Linux Environment"]

    O --> A
    A --> W
    W --> SSH
    SSH --> L
```

**Important distinction:**

The current System Agent provides terminal-based system interaction. It should not be described as full graphical desktop automation.

---

## 5. Technology Architecture

| Technology | Architectural Role |
|:---|:---|
| n8n | Main workflow automation and orchestration |
| LangChain | AI agent and tool integration components |
| OpenRouter | Language model access |
| Tavily | Internet search |
| Playwright | Browser automation |
| MCP | Communication with browser tools |
| Gmail | Email operations |
| Google Sheets | Persistent memory storage |
| Docker | Containerized deployment |
| Ubuntu Linux | Local operating environment |
| SSH | Remote terminal execution |

---

## 6. Workflow Organization

The project uses two main n8n workflows.

### Main ULTRON Workflow

File:

```text
../workflow/ultron.json
```

Contains the main conversational interface, AI orchestrator and specialist agent integrations.

### System Workflow

File:

```text
../workflow/system-workflow.json
```

Contains the separate workflow used by the System Agent for terminal and system operations.

The main workflow delegates supported system requests to this separate workflow.

---

## 7. Communication and Data Flow

A typical request follows this sequence:

1. The user submits a message through the chat interface.
2. The Main AI Orchestrator processes the message.
3. The orchestrator determines the required capability.
4. The appropriate specialist agent receives the task.
5. The specialist uses its configured integration or tool.
6. The result returns to the orchestrator.
7. The orchestrator prepares the user-facing response.

For example, a request to research a topic and email the findings may require the Search Agent followed by the Email Agent.

The actual execution sequence depends on the orchestrator's instructions and available tools.

---

## 8. Security and Permissions

ULTRON interacts with external accounts and operating-system resources. These capabilities require careful configuration.

Recommended practices:

- Keep API credentials outside public repositories.
- Use dedicated credentials for integrations.
- Restrict SSH access.
- Avoid unrestricted system permissions.
- Review commands before allowing sensitive operations.
- Protect Google Sheets and Gmail access.
- Review tools that can delete or modify data.
- Avoid exposing n8n or MCP endpoints publicly without appropriate protection.

Workflow exports should be reviewed and sanitized before publication.

---

## 9. Extensibility

ULTRON is designed to support additional specialist agents.

A future agent could provide capabilities such as:

- Calendar management.
- File analysis.
- Development assistance.
- Additional research tools.
- Voice interaction.
- Advanced desktop automation.

A new integration should have a clearly defined responsibility, appropriate permissions and a connection to the main orchestrator.

---

## 10. Future Architecture Goals

The long-term architecture aims to explore:

- More advanced task planning.
- Improved agent coordination.
- More reliable background memory operations.
- Voice-based interaction.
- Advanced graphical desktop control.
- Dynamic tool integration.
- Greater independence from n8n.
- A more independent, self-hosted assistant infrastructure.

These are development goals rather than claims that all capabilities are currently implemented.

---

<div align="center">

**ULTRON — ONE ASSISTANT. MULTIPLE AGENTS. AN EXPANDING ECOSYSTEM.**

</div>
