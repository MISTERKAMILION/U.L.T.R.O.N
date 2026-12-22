# ULTRON Agents

ULTRON uses a Main Orchestrator to route requests to four specialist agents. Each
agent works through the integrations configured in the n8n workflows; available
operations depend on those workflow nodes and credentials.

## Main Orchestrator

The Main Orchestrator receives messages from the chat interface, interprets the
requested outcome, selects an appropriate specialist, and combines the result
into a response. General conversation can be handled directly by the
orchestrator. It uses the configured language model and delegates supported
search, email, memory, or Linux system tasks to the corresponding agent.

## Search Agent

The Search Agent handles internet research and browser interaction. Tavily is
used for web search, while Playwright communicates through the Model Context
Protocol (MCP) for supported browser operations such as navigating pages,
reading content, and interacting with page elements. It is not responsible for
local operating-system administration.

## Email Agent

The Email Agent connects to Gmail through the configured n8n Gmail operations.
It can retrieve and read messages, search and analyze conversations, and perform
supported sending, reply, and management operations. Actions that send or modify
messages must respect the user's authorization.

## Memory Agent

The Memory Agent uses Google Sheets for persistent information storage. Its
design separates temporary context for current tasks and recent activity from
long-term information such as useful preferences, projects, decisions, and
summaries. The configured workflow and spreadsheet determine the exact read,
write, and update behavior; the goal is to preserve useful context without
storing every interaction unnecessarily.

## System Agent

The System Agent delegates supported system requests to a separate n8n workflow
and uses SSH to interact with a Linux environment. Depending on the configured
workflow, it can run terminal commands, inspect resources and processes, check
Docker services, diagnose errors, and perform supported system operations. It
provides terminal-based interaction, not full graphical desktop control.
