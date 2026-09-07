# langgraph_fly_base

**langgraph_fly_base** 是一套面向贷款销售场景的智能客服系统。它用 LangGraph 编排多轮对话，用 Milvus 做知识库检索与产品推荐，用 FastAPI 对外提供聊天页和知识库管理页。

仓库：https://github.com/liuyanqun0815/langgraph_fly_base

## 它解决什么问题

客户进线后，系统会先修复并分类问题，再走对应链路：闲聊、产品问答（RAG），或「收集贷款信息 → 用户确认 → 双库推荐 → 引导转化」。

## 核心能力

- 多轮对话与会话记忆（SQLite checkpoint）
- 知识库：Word / PDF / Excel 上传，稠密向量 + SPLADE 稀疏向量混合检索
- 产品推荐：`recommend_product` 与默认 QA 库并行 TopN，合并去重
- 信息确认：用户确认后才推荐，避免误推
- 敏感信息：仅在信息收集阶段做 Presidio 脱敏

## 技术栈

| 层 | 选型 |
|---|---|
| Web | FastAPI + Uvicorn + Jinja2 |
| 工作流 | LangGraph 1.x |
| LLM | DashScope（qwen-plus）/ 智谱回退 |
| 向量库 | Milvus 混合检索 |
| 数据 | SQLAlchemy 2.x + SQLite |
| 日志 | logging + `trace_id` 链路追踪 |

## 条目导航

- [[快速开始]]
- [[系统架构]]
- [[对话工作流]]
- [[知识库 RAG]]
- [[产品推荐]]
- [[HTTP 接口]]
- [[配置项]]
- [[本地开发与测试]]
- [[术语表]]
- [[常见问题]]
