# TriageDesk

[![Live Demo](https://shields.io)](https://ai.studio/apps/fde4648b-a10f-40fc-8b43-b9d57b915438?fullscreenApplet=true)
[![Watch the Demo](https://shields.io)](https://drive.google.com/file/d/1tZMYc-ukDXXXtoR2TLQqIU6Sl3HEufLC/view?usp=drivesdk)
# Chief of Staff AI Agent 
> **An intelligent, context-aware email assistant that reads, triages, drafts, and manages your Gmail inbox with human-in-the-loop approval.**
The **Chief of Staff AI Agent** is a next-generation workspace assistant built using the **Model Context Protocol (MCP)**. Instead of letting emails pile up or replying with generic AI templates, this agent automates the reading, prioritization, and drafting of email replies while keeping you in complete control through an approval gate.
---
## Features & Architecture
```mermaid
graph TD
    A[Gmail Inbox] -->|Read via MCP| B[Triage Engine]
    B -->|Metadata & Groq Classification| C[Priority & Category Labels]
    C -->|Ranked Digest| D[Drafting Engine]
    D -->|Context Recipe & Tone Profile| E[Personalized Reply Draft]
    E -->|Human-in-the-Loop Review| F[Draft Desk / Gate]
    F -->|Approve & Edit| G[Sent Email via MCP]
    F -->|Reject / Regenerate| D
```
### 1. Gmail MCP Integration (Read & Write)
- Connects to your inbox using the open-source **Gmail MCP Server** (acting as the "USB-C for AI").
- Performs secure OAuth authentication.
- Lists threads, fetches senders and subjects, and pulls full conversational threads.
### 2. The Triage Engine
- Feeds email thread metadata into a fast, free LLM (like **Groq**) to classify and categorize messages.
- Assigns priority labels (e.g., *Urgent*, *High*, *Medium*, *Low*) and tags (e.g., *Client*, *Newsletter*, *Internal*).
- Outputs a clean, ranked daily digest of emails requiring actual attention.
### 3. The Drafting Engine
- Injects full email threads, previous conversation history, and a personalized **Tone Profile** to draft responses in your authentic voice.
- Enforces guardrails such as the **"One-Ask Rule"** (focusing the reply on a single, clear next step) and specific length limits.
### 4. The Draft Desk (Human-in-the-Loop Guardrail)
- A secure gate that holds all drafted replies for review.
- Allows you to **Approve**, **Edit**, or **Reject** any response before it is sent back out via the Gmail MCP server.
---
## Technology Stack
- **Core**: Node.js / Python
- **Protocol**: Model Context Protocol (MCP)
- **APIs**: Gmail API (Google Workspace OAuth)
- **LLM / Inference**: Groq (for fast triaging) & Gemini / Claude (for context-rich drafting)
- **Interface**: Cline / VS Code with MCP Server configuration
---
## Getting Started
### Prerequisites
- Node.js (v18+) or Python 3.10+
- A Google Cloud Console project with the Gmail API enabled.
- Access to an LLM provider (e.g., Groq API key or Gemini API key).
### Installation & Setup
1. **Clone & Initialize Project**
   Create a dedicated directory for the project and configure the workspace:
   ```bash
   mkdir gmail-chief-of-staff
   cd gmail-chief-of-staff
   ```
2. **Configure the Gmail MCP Server**
   Follow the setup guide for the open-source Gmail MCP server. You will need to obtain `credentials.json` from the Google Cloud Console and complete the OAuth flow:
   ```bash
   npx @modelcontextprotocol/server-gmail
   ```
   Add the configuration to your MCP settings file (e.g., Cline's `mcp_config.json`):
   ```json
   {
     "mcpServers": {
       "gmail": {
         "command": "npx",
         "args": [
           "-y",
           "@modelcontextprotocol/server-gmail"
         ],
         "env": {
           "GD_CLIENT_ID": "YOUR_GOOGLE_CLIENT_ID",
           "GD_CLIENT_SECRET": "YOUR_GOOGLE_CLIENT_SECRET"
         }
       }
     }
   }
   ```
3. **Set Up the Triage and Drafting Engines**
   - Create your environment variables file (`.env`):
     ```env
     GROQ_API_KEY=your_groq_api_key
     TONE_PROFILE_PATH=./tone_profile.txt
     ```
   - Define your **Tone Profile** containing examples of how you write, greeting preferences, and formatting styles.
4. **Run Triage & Draft Review**
   Execute the triage script to print your prioritized digest and review pending drafts.
---
## Project Structure
```text
gmail-chief-of-staff/
├── README.md               # Project overview and documentation
├── package.json            # Dependencies and scripts
├── .env.example            # Template for environment variables
├── src/
│   ├── index.js            # Main agent orchestrator
│   ├── mcp/
│   │   └── gmail.js        # Gmail MCP connection wrapper
│   ├── engine/
│   │   ├── triage.js       # Classification & ranking logic (Groq)
│   │   └── drafter.js      # Reply drafting logic with tone injection
│   └── utils/
│       └── approval.js     # Human-in-the-loop CLI / UI gate
└── config/
    └── tone_profile.txt    # Your writing voice definition
```
---
