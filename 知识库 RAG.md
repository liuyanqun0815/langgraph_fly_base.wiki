# 知识库 RAG

**知识库 RAG** 把贷款问答文档切块写入 Milvus，产品解答专家节点检索后把 `page_content` 作为上下文交给 LLM。

## 上传与分块

- 支持 Word / PDF / Excel
- 通用上传按 `KB_CHUNK_SIZE`（默认 800）和 `KB_CHUNK_OVERLAP`（默认 120）分块
- Excel QA 另有专用上传类型 `xlsx_qa_upload`
- 默认集合：`DEFAULT_KB_COLLECTION=loan_qa`

## 检索方式

页面 `/kb/search` 支持：

| `query_type` | 含义 |
|---|---|
| `vector` | 稠密向量相似度 |
| `hybrid_search` | 稠密 + SPLADE 稀疏混合检索（主路径） |
| `keyword_search` | 关键词检索 |

使用**分区键**区分不同文件，检索时可按文件名过滤，避免相似文档交叉污染。

## 管理页面

启动后访问：

- 上传：http://127.0.0.1:8000/kb/upload_file
- 建库：http://127.0.0.1:8000/kb/create_collection
- 召回测试：http://127.0.0.1:8000/kb/search

当前仅启用 **Milvus**（`VECTOR_TYPE=milvus`）作为向量后端。

## 相关条目

- [[对话工作流]]
- [[产品推荐]]
- [[HTTP 接口]]
- [[配置项]]
