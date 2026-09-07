# HTTP 接口

**HTTP 接口**由 FastAPI 提供，页面用 Jinja2 渲染，流式对话用 SSE。

## 聊天

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/health` | 进程健康检查 |
| GET | `/api/chat` | 聊天页 |
| POST | `/api/chat` | 表单提交（整页刷新） |
| POST | `/api/chat/stream` | SSE 流式对话 |
| GET | `/health/chat-stream` | 流式接口探活 |
| GET | `/file/image-preview/{file_name}` | 图片预览 |

`/api/chat` 与 `/api/chat/stream` 需要会话 CSRF（表单字段 `csrfmiddlewaretoken`）。

SSE 事件类型：

- `meta`：分配或回传 `session_id`
- 中间增量：工作流输出
- `done`：结束
- `error`：异常信息

## 知识库

| 方法 | 路径 | 说明 |
|---|---|---|
| GET/POST | `/kb/upload_file` | 文档上传入库 |
| GET/POST | `/kb/search` | 召回测试 |
| GET/POST | `/kb/create_collection` | 创建 Milvus 集合 |
| POST | `/kb/upload_and_read_excel` | Excel 解析入库 |
| POST | `/kb/text_insert_milvus` | 纯文本写入 |

上传时表单字段：

- `file`：文件
- `collection_name`：目标集合
- `upload_type`：`general`（通用分块）或其他（Excel QA）

## 相关条目

- [[快速开始]]
- [[知识库 RAG]]
- [[系统架构]]
