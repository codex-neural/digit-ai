# DiGiT Project — Technical Analysis Summary

## 1️⃣ What This System Actually Is

DiGiT is not a chatbot. It is a Digital Twin Agentic AI SaaS platform that acts like a persistent AI assistant representing the user. 

### Core idea:
- AI that remembers the user
- AI that acts on tools
- AI that switches cognitive modes
- AI that automates real-world workflows

Think of it like:
- AI Operating System
- Personal AI + Work AI
- Persistent behavioral assistant

## 2️⃣ Core Product Concept

The system operates in two intelligent contexts.

### 🟢 Personal Mode
**Focus:** lifestyle, travel, habits, emotional support, fitness, meals, wellness
**Example tools:** Travel APIs, Fitness APIs, Recipe APIs, Habit Tracker

### 🔵 Work Mode
**Focus:** productivity, scheduling, automation, documentation, communication
**Example integrations:** Google Calendar, Gmail, Slack, Notion, Zoom, Google Docs

## 3️⃣ Core System Architecture

The platform is built with multiple layers.

### Frontend
- **Platform:** Mobile-first
- **Tech:** React Native, WebSocket chat, voice input, animated avatar, mode indicator
- **Latency target:** ⚡ <2 seconds response time

### Backend
- **Framework:** NestJS
- **Core services:** Auth Module, Chat Module, Tool Integration, Memory Manager, Mode Manager
- **API types:** REST, WebSockets

### AI Orchestrator Layer
- **Language:** Python
- **Responsibilities:** intent detection, mode detection, tool routing, personality control, memory injection, safety validation
- **Possible stack:** LangChain, LlamaIndex, OpenAI / Claude / Gemini, Vector DB

## 4️⃣ Memory Architecture

The platform uses 3 memory types:

1. **Short-Term Memory**
   - **Storage:** Redis
   - **Purpose:** last conversation context, session memory
   - **Retention:** 24–48 hours

2. **Long-Term Memory**
   - **Storage:** Vector DB (Pinecone, Weaviate)
   - **Stores:** preferences, habits, behavior patterns, work style

3. **Structured Memory**
   - **Database:** PostgreSQL
   - **Stores:** user profile, subscription, OAuth tokens, account data

## 5️⃣ Mode Switching Intelligence

The system can change between Personal ↔ Work in multiple ways.

**Switch Methods:**
1. UI Toggle
2. Location / time logic
3. Context detection
4. Secret trigger word

**Example logic:**
```text
If location == work OR time between 9–17
    Mode = Work
Else 
    Mode = Personal
```
⚠️ *Location data is not given to the AI, only used in system logic.*

## 6️⃣ AI Orchestrator Execution Flow

Every request goes through 8 steps.

- **Step 1:** User input (text or voice)
- **Step 2:** Mode detection
- **Step 3:** Intent classification
- **Step 4:** Memory injection (last messages, relevant embeddings, user preferences)
- **Step 5:** Tool routing 
- **Step 6:** Personality controller (Personal mode → warm, Work mode → concise)
- **Step 7:** Safety validation (hallucination, prompt injection, cross-mode leakage)
- **Step 8:** Response delivery (Stored in Redis, Vector DB, Postgres)

## 7️⃣ Database Structure

**PostgreSQL tables:**
- `users`, `user_profiles`, `conversations`, `messages`, `oauth_tokens`, `habits`, `tasks`

**Redis keys:**
- `session:{user_id}`, `mode:{user_id}`, `short_memory:{conversation_id}`

**Vector DB namespaces:**
- `personal_{user_id}`, `work_{user_id}` (Critical for data isolation)

## 8️⃣ Cloud Infrastructure

Recommended: **AWS**
- **Components:** EC2 / EKS (Kubernetes), RDS (Postgres), Redis, S3, CloudWatch, WAF
- **Deployment:** Docker, GitHub Actions, Blue/Green deployment

## 9️⃣ Scalability Strategy

- **Phase 1:** Monolithic backend.
- **Phase 2:** Microservices (AI Service, Memory Service, Tool Router)
- **Scaling:** Kubernetes autoscaling, Redis cluster, Postgres read replicas

## 🔟 Security

- **Compliance target:** Australian Privacy Law.
- **Security standards:** AES-256 encryption, TLS 1.3, RBAC, Rate limiting, OAuth token encryption, prompt injection filtering

## 1️⃣1️⃣ Orchestration Models

The document proposes two orchestration models.

**Option 1: Custom AI orchestrator (Python)**
- *Pros:* maximum control, enterprise scale

**Option 2: n8n automation**
- *Pros:* faster development, lower complexity
- *Cons:* limited scalability
