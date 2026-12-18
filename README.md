<img src="./assets/desk.svg" width="100%" alt="HarleenDance · AI Application Engineer · RAG, AI Agents & Full Stack">

<p align="center">
  <a href="https://github.com/HarleenDance/argus-ai"><strong>Argus AI</strong></a> · <a href="https://github.com/HarleenDance/AI-Coding-Workspace">AI Coding Workspace</a> · <a href="mailto:moniramina692@gmail.com">联系我</a> · <a href="https://github.com/HarleenDance/HarleenDance/blob/main/README.en.md">English</a>
</p>

你好，我是 **HarleenDance**，一名专注开发者工具的 AI 全栈工程师。我做过能检索项目代码的编程助手，最近在研究一个更难的问题——**AI 写完代码，怎么知道它改对了？**

## [Argus AI](https://github.com/HarleenDance/argus-ai) · 我的代码审查与交付平台

上午通过验收的 PR，下午又推了一次代码。早上的结论还能沿用吗？

在 Argus AI 里，团队可以把需求绑定到 GitHub Actions 工作流。新一轮运行或重试会让旧的验收记录进入待复验状态，评审人能对照提交号、测试结果和人工意见重新判断。

**[本地试用，无需模型密钥 →](https://github.com/HarleenDance/argus-ai#快速启动)**　 [查看审查报告](https://github.com/HarleenDance/argus-ai/blob/v0.27.0/docs/guide-images/review.png)　 [下载团队工具包](https://github.com/HarleenDance/argus-ai/releases/latest)　 [查看 CI](https://github.com/HarleenDance/argus-ai/actions/workflows/ci.yml)

<details>
<summary><strong>动手试试</strong> · 一次通过，一次建议修改，区别在哪？</summary>

启动后，进入「审查报告 → 新建审查」。不配置模型，分别提交这两个内置示例。

- **干净代码示例**　分页函数通过了本地规则检查。你还会补哪些边界测试？
- **SQL 注入示例**　报告标出 `app/db/users.py:15` 的字符串拼接，提醒评审人继续核对后续调用。

![Argus AI 内置 SQL 示例的规则审查结果，定位到第 15 行](https://raw.githubusercontent.com/HarleenDance/argus-ai/v0.27.0/docs/guide-images/review.png)

[查看审查评测用例](https://github.com/HarleenDance/argus-ai/blob/v0.27.0/backend/app/evals/review_evals.py) · [查看 CI 验收逻辑](https://github.com/HarleenDance/argus-ai/blob/v0.27.0/backend/app/services/team_ci.py)

</details>

## AI 应用开发 · 从问题看源码

| 我关注的问题 | 我在项目里的做法 |
| --- | --- |
| **RAG 检索**<br>向量服务不可用怎么办？ | [Argus AI](https://github.com/HarleenDance/argus-ai/blob/v0.27.0/backend/app/services/rag_service.py#L238-L332) 优先用向量相似度检索，向量不可用时回退到关键词匹配，并标明命中方式。 |
| **Agent 编排**<br>人什么时候能叫停？ | [AI Coding Workspace](https://github.com/HarleenDance/AI-Coding-Workspace/blob/cefdf509d9b0c768e2af4c57cc09484e473919e0/aI-coding-workspace-backend/app/engine/workflow.py#L18-L99) 用 LangGraph 在写代码前暂停，等人确认计划。测试或审查未通过时，限制重试次数。 |
| **工具调用**<br>助手刚才做了什么？ | [AI Agent Project](https://github.com/HarleenDance/ai-agent-project/blob/5d1514d5ce04fe62a39c270dc9778fee17217982/server/agent/index.js#L47-L103) 用 LangChain 调用工具，将工具名称、输入和结果分步返回给前端。 |
| **上下文与可观测性**<br>如何排查异常回答？ | [AI Chat Java](https://github.com/HarleenDance/ai-chat-java/blob/main/src/main/java/com/ai/chat/service/AiService.java#L51-L110) 根据意图选择提示词，带上最近的对话，并记录模型、耗时、Token 用量或错误信息。 |
| **模型评测**<br>换模型后效果如何？ | [Argus AI 评测模块](https://github.com/HarleenDance/argus-ai/blob/v0.27.0/backend/app/services/eval_service.py#L339-L399) 用人工确认的样本重复评测需求拆解、测试生成和代码审查，保留每轮结果。 |
| **Skill 迭代**<br>失败经验怎么复用？ | [DSH Skill Evolution](https://github.com/HarleenDance/dsh-skill-evolution/blob/main/src/engine.ts#L224-L286) 在本地记录成功、失败和风险反馈，根据评分与近期反馈生成下一轮改进计划。 |

<details>
<summary><strong>全栈开发工具箱</strong> · Python / TypeScript / Java</summary>

- **模型与编排**　LangGraph、LangChain、MCP、OpenAI 兼容接口
- **服务与数据**　FastAPI、Spring Boot、Node.js、PostgreSQL、pgvector、Redis
- **交互与交付**　React、Vue、Monaco、SSE、WebSocket、Docker、GitHub Actions

想自己写一个编程助手？我在 [Mini Coding Agent 学习版](https://github.com/HarleenDance/mini-coding-agent) 里整理了从模型接口、工具调用到会话管理的学习材料。

</details>

## 一起做点有用的工具

**深圳 / 广州**　·　正在寻找 AI 应用开发与全栈工程方向的工作机会。

欢迎聊编程助手、知识检索和开发者工具，也欢迎带着一个具体的审查误报来找我。

[moniramina692@gmail.com](mailto:moniramina692@gmail.com)　 · 　[给 Argus AI 提建议](https://github.com/HarleenDance/argus-ai/issues/new/choose)

<p align="center">
  <img width="23%" alt="猫咪敲键盘" src="https://github.com/user-attachments/assets/5a95b21d-2a09-4cc4-a03b-59c0ba7f2c33" />
  <img width="23%" alt="猫咪与笔记本电脑" src="https://github.com/user-attachments/assets/0c29f114-191d-443a-a738-a4a192c627e0" />
  <img width="23%" alt="小猫坐在电脑前" src="https://github.com/user-attachments/assets/9fb039ce-4e62-41b7-aa5d-702ed10d99b3" />
  <img width="23%" alt="橘猫盯着终端" src="https://github.com/user-attachments/assets/4d401987-f190-4288-ac90-bd27e9138ef3" />
</p>
