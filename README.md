# BookLeaf AI Publishing Support System

This project is an AI-powered publishing support workflow built using n8n, Google Sheets, and LLMs as part of the BookLeaf AI Automation Assignment.

The goal of this system was to simulate how a real publishing support team could use AI to handle author queries intelligently while maintaining conversational continuity, reducing hallucinations, and protecting sensitive user information.

Instead of building a basic chatbot, I focused on designing a modular AI orchestration workflow that can:
- understand user intent,
- decide when retrieval is needed,
- retrieve information from multiple sources,
- maintain session memory,
- and escalate uncertain queries safely.

---

# What This System Can Do

The workflow can handle:
- publishing status queries
- royalty-related questions
- dashboard support
- add-on service queries
- author account-related requests
- general publishing FAQs

The system dynamically decides whether:
- database retrieval is required,
- knowledge base retrieval is required,
- or a direct conversational response is enough.

---

# How The Workflow Works

The workflow starts with a chat trigger where user messages are received.

The system then restores session memory so the user does not need to repeatedly enter their email during the same conversation.

After that, the message is passed into a routing AI layer that analyzes:
- user intent,
- retrieval requirements,
- and confidence level.

Based on this decision, the workflow intelligently routes the request into:
- database retrieval,
- knowledge base retrieval,
- direct response handling,
- or escalation flow.

---

# Session Memory

One important feature of this workflow is session-based identity management.

Once a user provides their email, the workflow remembers it throughout the session using workflow static memory inside n8n.

This creates a smoother conversational experience and allows multi-turn interactions like:

```text
User:
"My email is yash@gmail.com"

Later:
"What is my royalty status?"
```

without requiring the user to re-enter their email.

---

# Lightweight RAG Implementation

For the knowledge base system, I implemented a lightweight RAG-style retrieval pipeline without using paid vector databases.

The workflow:
1. retrieves KB chunks from Google Sheets,
2. scores them using keyword relevance logic,
3. selects the most relevant chunks,
4. merges them into a single context,
5. and sends them into the response generation model.

This approach was chosen because the project needed to remain completely free and deployable without external vector infrastructure.

---

# Privacy & Security Handling

A major focus of the project was preventing accidental exposure of author information.

The AI is instructed to:
- never expose full author profiles,
- never dump all database fields,
- and only answer the exact information requested by the user.

For example:
- asking for royalty status returns only royalty status,
- asking for ISBN returns only ISBN,
- and simply providing an email does not expose account data automatically.

---

# Hallucination Prevention & Escalation

The workflow includes multiple safeguards against hallucinations.

If:
- no reliable context is found,
- confidence is too low,
- or the query falls outside supported boundaries,

the workflow escalates the conversation instead of generating unsupported answers.

Example escalation response:

```text
"I’m not fully confident about this query. Let me escalate this to a human support representative."
```

---

# Conversation Logging

All conversations are logged into Google Sheets for:
- observability,
- debugging,
- audit tracking,
- and conversation history.

The logs include:
- session ID,
- user message,
- assistant response,
- timestamps,
- and routing metadata.

---

# Tech Stack

- n8n → workflow orchestration
- Google Gemini / OpenRouter → LLM processing
- Google Sheets → author database + knowledge base
- JavaScript nodes → retrieval and ranking logic
- n8n Chat Interface → frontend interaction

---

# Key Things I Focused On

While building this project, I focused heavily on:
- workflow architecture,
- retrieval orchestration,
- session memory,
- hallucination prevention,
- modular design,
- and privacy-aware AI responses.

The objective was to build something closer to a production-style AI support system rather than only a simple chatbot.

---

# Future Improvements

If this system were scaled further, I would improve it using:
- PostgreSQL / Supabase instead of Google Sheets
- vector embeddings and semantic search
- Redis-based session memory
- OTP-based verification
- human support dashboard
- advanced multi-agent orchestration

---

# Loom Demo

https://www.loom.com/share/9612338af6d54d528ad85723f0011971

---

# Self Evaluation

| Area | Rating |
|---|---|
| n8n Workflow Development | 8/10 |
| AI Workflow Architecture | 8.5/10 |
| LLM Integration | 7.5/10 |
| Debugging & Troubleshooting | 8/10 |
| Automation Thinking | 8.5/10 |

---

# Author

### Abhishek Tyagi

AI Automation & Workflow Developer

Focused on:
- AI Agents
- Workflow Automation
- RAG Systems
- LLM Integrations
- n8n Automation Architecture
