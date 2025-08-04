# CortexFlow AI - Agentic Chat & Workflow Engine

## Project Overview

CortexFlow AI is a full-stack, production-grade agentic chat platform that goes beyond simple conversation. Powered by state-of-the-art LLMs (Anthropic Claude, OpenAI GPT), it can **think, plan, and execute** using a wide variety of tools and APIs—just like a true AI agent. Users interact through a real-time streaming chat UI, while behind the scenes, the system dynamically orchestrates LLM reasoning, prompt engineering, memory, tool-calling, and data persistence.

---

## 🚀 Key Features

- **Real-time streaming chat** (SSE) with incremental token rendering
- **Agentic workflows** using LangGraph + Wxflows (tool calling + decision routing)
- **Smart prompt caching** that reduces token usage and lowers cost
- **Persistent chat history** backed by Convex (serverless DB)
- **Secure user auth** via Clerk (session + identity management)
- **Extensible tooling** via Wxflows tool registry (add your own tools)
- **Modern stack**: Next.js 15, Turbopack, Tailwind CSS, React 19

---

## 🧩 Tech Stack

- **Frontend**: Next.js 15 (App Router), React 19, Tailwind CSS
- **Authentication**: Clerk
- **Backend DB**: Convex (serverless persistence + functions)
- **Agent Framework**: LangChain + LangGraph (state graphs, caching, streaming)
- **Tool Orchestration**: Wxflows SDK (tool registry + execution)
- **LLMs**: Anthropic Claude (via `@langchain/anthropic`)
- **Streaming**: Server-Sent Events (SSE) for incremental UI updates

---

## 🔧 Getting Started (Local)

### 1) Prerequisites

- Node.js (recommended latest LTS)
- pnpm (project uses pnpm)
- Convex account + CLI (`npm i -g convex`)
- Clerk account (for auth)
- Wxflows account / tool registry (for tool execution)
- Anthropic API key (or swap to another model as needed)

### 2) Clone + Install

```bash
pnpm install
```

### 3) Configure Environment Variables

Create a `.env.local` in the project root with the following values:

```env
# Convex
NEXT_PUBLIC_CONVEX_URL=YOUR_CONVEX_URL

# Clerk (required for authentication)
# See Clerk docs for values like CLERK_JWT_ISSUER_DOMAIN + frontend API keys
CLERK_JWT_ISSUER_DOMAIN=YOUR_CLERK_JWT_ISSUER_DOMAIN

# Wxflows (tool execution engine)
WXFLOWS_ENDPOINT=https://YOUR_WXFLOWS_ENDPOINT
WXFLOWS_APIKEY=YOUR_WXFLOWS_API_KEY

# LLM Provider
ANTHROPIC_API_KEY=YOUR_ANTHROPIC_API_KEY
```

> ⚠️ The app currently uses **Anthropic Claude** via LangChain. You can swap to another model provider by updating `lib/langgraph.ts`.

### 4) Run Convex (local dev)

```bash
convex dev
```

> This spins up the Convex local dev server and deploys the schema in `convex/schema.ts`.

### 5) Start the App

```bash
pnpm dev
```

Visit `http://localhost:3000` and authenticate to begin using the agentic chat.

---

## 🧠 How it Works (High Level)

1. **UI sends a message**: Frontend streams user input to `/api/chat/stream`.
2. **LangGraph workflow**: `lib/langgraph.ts` builds a state graph and invokes the LLM with tool bindings.
3. **Tool execution**: If the LLM requests a tool, LangGraph routes the call through Wxflows tools (via `@wxflows/sdk`).
4. **Streaming output**: Responses are streamed back to the UI via SSE (token-by-token).
5. **Persistence**: Chats + messages are stored in Convex (`convex/schema.ts`).

---

## 🗂️ Project Structure

- `app/` – Next.js app routes, pages, and API endpoints
- `components/` – UI components (chat interface, message bubbles, sidebar)
- `lib/` – core logic (LangGraph workflow, Convex client setup, utilities)
- `convex/` – Convex schema + functions + auth config
- `wxflows/` – Wxflows GraphQL tooling definitions
- `docs/` – documentation assets (PDF)

---

## 📄 Documentation

The full project documentation is available at `docs/Agentic_AI_Saas_Documentation.pdf`.

---

## 🧪 Scripts

- `pnpm dev` – Run Next.js locally (Turbopack)
- `pnpm build` – Build for production
- `pnpm start` – Start production server
- `pnpm lint` – Run ESLint

---

## 🤝 Contributing

Feel free to open issues or pull requests. This project is designed to be extended with additional tools, workflows, and model providers.
