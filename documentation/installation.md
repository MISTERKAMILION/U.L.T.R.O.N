# ULTRON — Installation and Setup Guide

<div align="center">

### DEPLOY YOUR PERSONAL AI ASSISTANT

**Linux · Windows · Docker · n8n · AI Integrations**

</div>

---

## 1. Introduction

This document explains how to install and configure ULTRON on Linux and Windows.

ULTRON is built around n8n and requires several external services to provide its different capabilities.

The installation process includes:

1. Preparing the operating system.
2. Installing Docker.
3. Deploying n8n.
4. Importing ULTRON workflows.
5. Configuring the AI model.
6. Connecting external integrations.
7. Configuring browser automation.
8. Configuring system access.
9. Testing the assistant.

### Important

Importing the workflow files does not automatically configure external services.

Each installer must configure their own API credentials, Google integrations, service endpoints and system permissions.

---

# 2. System Requirements

### Recommended Environment

| Component | Requirement |
|:---|:---|
| Operating System | Ubuntu/Linux or Windows 10/11 |
| Virtualization | Enabled for Docker |
| Container Platform | Docker Desktop or Docker Engine |
| Orchestration | n8n |
| AI Provider | OpenRouter |
| Web Search | Tavily |
| Browser Automation | Playwright MCP |
| Email | Gmail account |
| Memory | Google Sheets |
| System Integration | SSH access to Linux |

### Required Accounts

Prepare the following accounts:

- OpenRouter — language model access.
- Tavily — web search.
- Google — Gmail and Google Sheets integrations.

---

# 3. Linux Installation

This section uses Ubuntu as the reference Linux distribution.

## Step 1 — Update the System

Open a terminal and execute:

```bash
sudo apt update
sudo apt upgrade -y
```

Install basic utilities:

```bash
sudo apt install -y curl git wget ca-certificates
```

## Step 2 — Install Docker

Install Docker Engine using the official Docker installation instructions for your Linux distribution.

After installation, verify:

```bash
docker --version
docker compose version
```

If Docker requires elevated permissions, either use `sudo` or configure the appropriate Docker group permissions.

**Security note:** Membership in the Docker group grants powerful access to the host system.

## Step 3 — Create the n8n Directory

Create a directory for the deployment:

```bash
mkdir -p ~/ultron/n8n
cd ~/ultron/n8n
```

Create a Docker Compose file:

```bash
nano docker-compose.yml
```

Add:

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: ultron-n8n

    restart: unless-stopped

    ports:
      - "5678:5678"

    environment:
      - GENERIC_TIMEZONE=UTC
      - TZ=UTC
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}

    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

For a local deployment, this example publishes n8n on port `5678`.

You can change the timezone variables to your own timezone.

For production, consider pinning a tested n8n image version instead of automatically using `latest`.

## Step 4 — Configure the Environment

Create an environment file:

```bash
nano .env
```

Add a unique encryption key:

```env
N8N_ENCRYPTION_KEY=REPLACE_WITH_A_LONG_RANDOM_SECRET
```

Generate a suitable random value with:

```bash
openssl rand -hex 32
```

Use the generated value in your `.env` file.

**Important:** Keep this encryption key safe. Losing it can prevent n8n from decrypting stored credentials.

Protect the file:

```bash
chmod 600 .env
```

## Step 5 — Start n8n

Execute:

```bash
docker compose up -d
```

Check the container:

```bash
docker ps
```

View logs:

```bash
docker compose logs -f n8n
```

Open your browser:

```text
http://localhost:5678
```

Complete the initial n8n account setup.

---

# 4. Windows Installation

The recommended Windows setup uses Docker Desktop with the WSL 2 backend.

## Step 1 — Prepare Windows

Make sure your computer supports virtualization.

Open PowerShell as Administrator:

```powershell
wsl --install
```

Restart Windows if requested.

Check the WSL installation:

```powershell
wsl --status
```

If necessary, configure WSL 2:

```powershell
wsl --set-default-version 2
```

## Step 2 — Install Docker Desktop

Download Docker Desktop from the official website:

https://www.docker.com/products/docker-desktop/

Install Docker Desktop.

During setup:

- Enable the WSL 2 backend.
- Enable integration with your Linux distribution if you plan to use one.
- Restart Windows if required.

Open Docker Desktop and wait until the engine is running.

Verify the installation in PowerShell:

```powershell
docker --version
docker compose version
```

## Step 3 — Create the ULTRON Directory

Open PowerShell:

```powershell
mkdir C:\ULTRON
cd C:\ULTRON
mkdir n8n
cd n8n
```

## Step 4 — Create Docker Compose Configuration

Create the file:

```powershell
notepad docker-compose.yml
```

Paste the following:

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: ultron-n8n

    restart: unless-stopped

    ports:
      - "5678:5678"

    environment:
      - GENERIC_TIMEZONE=UTC
      - TZ=UTC
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}

    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

Save the file.

## Step 5 — Create the Environment File

Create:

```powershell
notepad .env
```

Add:

```env
N8N_ENCRYPTION_KEY=REPLACE_WITH_A_LONG_RANDOM_SECRET
```

Replace the placeholder with a unique random secret.

Keep this file private.

## Step 6 — Start n8n

In PowerShell:

```powershell
docker compose up -d
```

Check the container:

```powershell
docker ps
```

Open:

```text
http://localhost:5678
```

Complete the initial n8n account setup.

---

# 5. Import ULTRON Workflows

Once n8n is running, import the exported workflows.

From the repository root, the exported workflows are located at:

```text
workflow/
├── ultron.json
└── system-workflow.json
```

### Step 1 — Import the Main Workflow

1. Open the n8n dashboard.
2. Navigate to the workflow section.
3. Select the option to import a workflow.
4. Choose `workflow/ultron.json` from the repository.
5. Review the imported nodes.
6. Save the workflow.

### Step 2 — Import the System Workflow

1. Create or open the workflow import interface.
2. Import `workflow/system-workflow.json` from the repository.
3. Review its nodes.
4. Save the workflow.

### Step 3 — Configure Workflow Connections

The main workflow must be connected to the System Agent workflow using the correct workflow reference.

If the workflow IDs differ from the original installation, update the relevant reference.

Also review any webhook URLs, internal service addresses and environment-specific configuration.

**Do not assume that workflow IDs from another installation will work on your machine.**

---

# 6. Configure the AI Model

ULTRON uses OpenRouter for language model access.

### Step 1 — Create an OpenRouter Account

Visit:

https://openrouter.ai/

Create an account and generate an API key.

### Step 2 — Configure n8n

1. Open n8n.
2. Navigate to Credentials.
3. Create the appropriate OpenRouter credential or configure the authentication required by your imported model node.
4. Enter your API key.
5. Save the credential.

### Step 3 — Connect the Model

Open the relevant AI model nodes.

Verify:

- The model provider.
- The selected model.
- The credential connection.
- The model configuration.

The original project used `openrouter/free` as a model selection.

Model availability and free-tier limits can change. Select a currently available model if the original selection is no longer supported.

---

# 7. Configure Web Search

ULTRON uses Tavily for internet research.

### Step 1 — Create an Account

Visit:

https://tavily.com/

Create an account and obtain an API key.

### Step 2 — Configure n8n

1. Open n8n Credentials.
2. Configure the Tavily authentication required by the imported node.
3. Enter your API key.
4. Save the credential.

### Step 3 — Test Search

Execute the Search Agent with a simple research request.

Example:

```text
Search for the latest developments in artificial intelligence.
```

Verify that the agent returns relevant search results.

---

# 8. Configure Playwright MCP

Playwright provides browser interaction for the Search Agent.

The integration uses the Model Context Protocol (MCP).

### Requirements

- Node.js, if required by your MCP deployment.
- Playwright MCP server.
- A supported browser installation.
- Network connectivity between the MCP server and n8n.

### Step 1 — Install the MCP Server

Follow the current installation instructions for the Playwright MCP server:

https://github.com/microsoft/playwright-mcp

Install the server and its required browser dependencies.

### Step 2 — Start the MCP Server

Configure the MCP server to listen on an address accessible to n8n.

For example, a host-based deployment might use:

```text
http://localhost:8931/mcp
```

The actual address depends on where the MCP server is running.

### Step 3 — Configure n8n

Open the MCP Client node in the Search Agent.

Set its connection URL to the address reachable from the n8n environment.

Examples:

| Deployment | Example Address |
|:---|:---|
| n8n and MCP on same host network | `http://localhost:8931/mcp` |
| n8n in Docker, MCP on host | `http://host.docker.internal:8931/mcp` |
| MCP on another machine | `http://SERVER_IP:8931/mcp` |

On Linux Docker installations, `host.docker.internal` may require additional host-gateway configuration.

Only expose the MCP service to trusted networks. Do not expose an unauthenticated browser-control endpoint directly to the public internet.

### Step 4 — Test Browser Interaction

Test with a simple request:

```text
Open a website and tell me its title.
```

Verify that:

- The MCP connection succeeds.
- Playwright starts correctly.
- A browser page opens.
- The Search Agent receives the result.

---

# 9. Configure Gmail

The Email Agent requires Gmail access.

### Step 1 — Prepare Google Access

Use a Google account with Gmail access.

Configure the appropriate Google OAuth authentication for the n8n Gmail integration.

Depending on the integration configuration, this may require:

- A Google Cloud project.
- Gmail API enabled.
- OAuth consent configuration.
- OAuth client credentials.
- Authorized redirect URI.

Follow the current n8n Gmail credential setup instructions.

### Step 2 — Connect Gmail to n8n

1. Open n8n Credentials.
2. Create the appropriate Gmail OAuth credential.
3. Complete the authorization process.
4. Save the credential.

### Step 3 — Connect Gmail Nodes

Open the Email Agent and verify that its Gmail nodes use the correct credential.

### Step 4 — Test

Start with a read-only request:

```text
Find my latest three emails.
```

After confirming retrieval works, test other supported operations.

Sending, deleting or modifying emails should be tested carefully.

---

# 10. Configure Google Sheets Memory

The Memory Agent uses Google Sheets for persistent information storage.

### Step 1 — Create a Google Sheet

Create a spreadsheet for ULTRON memory.

The project uses two logical worksheets:

```text
ULTRON_MEMORY
│
├── TEMP_MEMORY
│
└── LONG_TERM_MEMORY
```

Use the column structure expected by your exported workflow.

The original project design separates temporary conversational context from longer-term information.

### Step 2 — Configure Google Authentication

Configure Google Sheets authentication in n8n.

Depending on the authentication method, this may require Google Cloud OAuth credentials or an appropriate service account.

### Step 3 — Connect the Spreadsheet

Open the Google Sheets nodes in the Memory Agent.

Configure:

- Google Sheets credential.
- Spreadsheet reference.
- Worksheet names.
- Expected column mappings.

### Step 4 — Test Memory

Test temporary memory operations first.

Then test long-term memory operations.

Verify that the agent reads and writes to the intended worksheet.

**Important:** Do not connect a public spreadsheet containing sensitive personal information.

---

# 11. Configure the System Agent

The System Agent requires access to a Linux environment through SSH.

This applies to both Linux and Windows installations.

### Linux

On an Ubuntu host, install and configure the SSH server if it is not already available.

```bash
sudo apt update
sudo apt install openssh-server
```

Check its status:

```bash
sudo systemctl status ssh
```

If necessary:

```bash
sudo systemctl enable --now ssh
```

Determine the host's network address:

```bash
hostname -I
```

Configure SSH access for the n8n environment.

### Windows

The System Agent is designed for Linux terminal operations.

For Windows users, the recommended approach is to use an Ubuntu environment through WSL 2 or a separate Linux machine.

For a WSL 2 setup:

1. Install Ubuntu through WSL.
2. Open the Ubuntu terminal.
3. Install and configure the SSH server.
4. Make sure the n8n environment can reach the SSH service.
5. Configure the SSH connection in n8n.

Alternatively, use a separate Ubuntu server accessible through SSH.

### Configure SSH in n8n

1. Open the SSH credential configuration.
2. Enter the Linux host address.
3. Enter the SSH username.
4. Configure the appropriate authentication method.
5. Test the connection.
6. Connect the SSH operation to the System Agent workflow.

Use restricted permissions wherever possible.

**Security warning:** The System Agent can execute terminal commands. Only give it the permissions it actually needs. Avoid unrestricted root access.

---

# 12. Environment and Network Configuration

The main ULTRON workflow and its external services must be able to communicate.

Pay particular attention to:

| Service | Requirement |
|:---|:---|
| n8n | Accessible through the configured chat interface |
| OpenRouter | Outbound internet access |
| Tavily | Outbound internet access |
| Playwright MCP | Reachable from n8n |
| Gmail | Valid Google authentication |
| Google Sheets | Valid Google authentication |
| SSH | Reachable Linux host and valid credentials |

When n8n runs inside Docker, `localhost` refers to the container itself.

This is a common source of connection problems.

Use the appropriate Docker networking address when connecting to services running outside the container.

---

# 13. Testing Checklist

After completing the installation, test each component separately.

| Test | Expected Result |
|:---|:---|
| Main Chat | Assistant receives and responds to messages |
| AI Model | Model responds successfully |
| Search Agent | Returns web research results |
| Playwright MCP | Opens and interacts with a webpage |
| Email Agent | Retrieves and reads emails |
| Gmail Sending | Sends an authorized test message |
| Memory Agent | Reads and writes memory records |
| System Agent | Executes an approved Linux diagnostic command |

### Example Test Requests

**General conversation**

```text
Explain what ULTRON can currently do.
```

**Web research**

```text
Research the latest developments in robotics.
```

**Browser interaction**

```text
Open a website and read its main heading.
```

**Email**

```text
Find my latest emails and summarize them.
```

**Memory**

```text
Store a temporary note about my current project.
```

**System**

```text
Check the available RAM on the Linux machine.
```

Do not test destructive system or email operations during initial setup.

---

# 14. Troubleshooting

### n8n Does Not Start

Check Docker:

```bash
docker ps -a
```

Inspect logs:

```bash
docker compose logs n8n
```

Check that port `5678` is not already occupied.

### Cannot Connect to n8n

Verify:

- Docker is running.
- The container is healthy.
- Port `5678` is available.
- The browser is accessing the correct host.

### OpenRouter Errors

Check:

- API key validity.
- Selected model availability.
- Account limits.
- Model configuration.

### Tavily Search Fails

Check the API key and the authentication configuration of the Tavily node.

### Playwright MCP Does Not Connect

Check:

- MCP server process.
- Server listening port.
- MCP endpoint.
- Docker network connectivity.
- Browser installation.
- Host firewall rules.

### Gmail Authentication Fails

Check Google OAuth configuration, redirect URIs and credential permissions.

### Google Sheets Does Not Work

Check the spreadsheet reference, worksheet names, permissions and column mappings.

### SSH Connection Fails

Check:

- SSH server status.
- Host address.
- Username.
- Authentication.
- Firewall rules.
- Network connectivity from n8n.

---

# 15. Maintenance and Updates

### Update n8n

Before updating, back up your n8n data and verify your encryption key.

For a Docker Compose deployment:

```bash
docker compose pull
docker compose up -d
```

Check the updated service:

```bash
docker compose logs -f n8n
```

Test ULTRON after updating.

### Backups

Maintain backups of:

- n8n persistent data.
- Workflow JSON exports.
- Important configuration files.
- Encryption key, stored securely.
- Any external data that is not otherwise backed up.

Do not commit secrets or private backup files to GitHub.

---

# 16. Security Recommendations

ULTRON integrates with email accounts, persistent storage and operating-system tools.

Security should be considered throughout installation and operation.

Recommended practices:

1. Use unique API credentials.
2. Keep secrets in secure credential storage.
3. Do not publish `.env` files.
4. Restrict access to n8n.
5. Protect MCP endpoints.
6. Use restricted SSH accounts.
7. Avoid unnecessary administrative privileges.
8. Review destructive operations.
9. Back up important information.
10. Keep software and dependencies updated.

Never publish:

- API keys.
- Passwords.
- OAuth tokens.
- SSH private keys.
- Private workflow credentials.
- Personal information.
- Private infrastructure endpoints.

---

# 17. Final Verification

Before considering the installation complete, confirm:

- [ ] Docker is running.
- [ ] n8n is accessible.
- [ ] Main ULTRON workflow is imported.
- [ ] System workflow is imported.
- [ ] OpenRouter is configured.
- [ ] Tavily is configured.
- [ ] Playwright MCP is reachable.
- [ ] Gmail is connected.
- [ ] Google Sheets is connected.
- [ ] SSH access is working.
- [ ] Each specialist agent has been tested.
- [ ] Main orchestrator can delegate tasks.
- [ ] Sensitive credentials are protected.

---

<div align="center">

# U L T R O N

### INSTALLATION COMPLETE. THE ECOSYSTEM IS READY.

**One Assistant. Multiple Agents. An Expanding Ecosystem.**

</div>
