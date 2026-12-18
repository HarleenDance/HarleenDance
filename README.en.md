<img src="./assets/desk.svg" width="100%" alt="HarleenDance · AI Application Engineer · RAG, AI Agents & Full Stack">

<p align="center">
  <a href="https://github.com/HarleenDance/argus-ai"><strong>Argus AI</strong></a> · <a href="https://github.com/HarleenDance/AI-Coding-Workspace">AI Coding Workspace</a> · <a href="mailto:moniramina692@gmail.com">Email me</a> · <a href="https://github.com/HarleenDance">简体中文</a>
</p>

Hi, I'm **HarleenDance**. I build AI tools for developers, from code search to agents that plan and edit across files. The question I'm working on now is **how do we know an AI-generated change is ready to merge?**

## [Argus AI](https://github.com/HarleenDance/argus-ai) · Self-hosted code review

A teammate signs off on a change in the morning. Another commit lands that afternoon. Which version did they actually review?

Argus AI links requirements to GitHub Actions runs. When a new run or retry comes in, the previous sign-off needs another look. Reviewers can compare the commit SHA, test results and human feedback before approving again.

**[Try it without an API key →](https://github.com/HarleenDance/argus-ai/blob/main/README.en.md#run-locally)** · [Sample report](https://github.com/HarleenDance/argus-ai/blob/v0.27.0/docs/guide-images/review.png) · [Downloads](https://github.com/HarleenDance/argus-ai/releases/latest) · [CI](https://github.com/HarleenDance/argus-ai/actions/workflows/ci.yml)

## Engineering decisions in code

| Question | Implementation |
| --- | --- |
| What if embeddings are unavailable? | [Argus AI](https://github.com/HarleenDance/argus-ai/blob/v0.27.0/backend/app/services/rag_service.py#L238-L332) falls back to keyword matching and records how each result was found. |
| When can a developer intervene? | [AI Coding Workspace](https://github.com/HarleenDance/AI-Coding-Workspace/blob/cefdf509d9b0c768e2af4c57cc09484e473919e0/aI-coding-workspace-backend/app/engine/workflow.py#L18-L99) pauses a LangGraph workflow for plan approval before editing. Failed tests or reviews trigger bounded retries. |
| Which tools did the agent call? | [AI Agent Project](https://github.com/HarleenDance/ai-agent-project/blob/5d1514d5ce04fe62a39c270dc9778fee17217982/server/agent/index.js#L47-L103) streams LangChain tool names, inputs and results to the client. |
| How do I investigate a bad reply? | [AI Chat Java](https://github.com/HarleenDance/ai-chat-java/blob/main/src/main/java/com/ai/chat/service/AiService.java#L51-L110) selects a prompt by intent, includes recent messages and logs latency, token usage and errors. |
| How do I compare models? | [Argus AI evaluations](https://github.com/HarleenDance/argus-ai/blob/v0.27.0/backend/app/services/eval_service.py#L339-L399) run confirmed cases for task planning, test generation and code review, with results saved for comparison. |
| What can we learn from failed runs? | [DSH Skill Evolution](https://github.com/HarleenDance/dsh-skill-evolution/blob/main/src/engine.ts#L224-L286) uses local feedback and heuristic scoring to suggest revisions to each skill. |

I work across Python, TypeScript and Java, using FastAPI, React, Vue, Spring Boot, PostgreSQL, Docker and GitHub Actions. My [Mini Coding Agent learning project](https://github.com/HarleenDance/mini-coding-agent) is an adaptation for exploring tool calls, model interfaces and session management.

## Get in touch

Based in Shenzhen / Guangzhou, China. I'm open to AI application and full-stack engineering roles. If you have an interesting false positive from a code review, I'd love to hear about it.

[moniramina692@gmail.com](mailto:moniramina692@gmail.com) · [Send feedback on Argus AI](https://github.com/HarleenDance/argus-ai/issues/new/choose)
