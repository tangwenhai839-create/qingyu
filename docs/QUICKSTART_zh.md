# ChatGPT 对话导入与查询快速入门

[English](QUICKSTART.md)

本指南从克隆仓库开始，带你搭建 Gateway、导入 ChatGPT 导出文件，再查询其中的对话和消息。所有 curl 示例都访问 `http://127.0.0.1:8000`。下文的接口路径、状态码和 JSON 结构与 `gateway/app` 下的实现一致，详见 `api_import.py`、`api_evidence.py`、`evidence/schemas.py` 和 `importers/status.py`。

关于监听地址、TLS、数据卷和备份，请参阅 [DEPLOYMENT.md](DEPLOYMENT.md)。Windows 命令和令牌轮换步骤见 [gateway/README.md](../gateway/README.md)。

你需要 Python 3.12、PostgreSQL 16 和一个 ChatGPT 导出压缩包。压缩包的文件名必须以 `.zip` 结尾，包内必须有 `conversations.json`。本指南默认使用 Docker Compose v2 启动数据库，命令是 `docker compose up -d db`。

## 1. 克隆仓库、配置环境、迁移数据库并启动服务

在终端中运行以下命令。

```bash
git clone https://github.com/tangwenhai839-create/qingyu.git
cd qingyu/gateway
python3.12 -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"

cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

启动服务前，编辑 `gateway/.env`。

- `POSTGRES_PASSWORD` 用于设置数据库密码。在宿主机上运行时，`DATABASE_URL` 中也要填写同一密码。连接地址的格式为 `postgresql+psycopg://qingyu:<password>@127.0.0.1:5432/qingyu`。密码中的 `@`、`:`、`/` 和 `%` 在 URL 中需要用百分号编码。
- `API_TOKEN` 是操作员的 Bearer 令牌。导入和重试接口接受此令牌，也接受 `API_TOKENS` 中的任一令牌。
- `EVIDENCE_READ_API_TOKEN` 是读取证据的 Bearer 令牌，适用于 `/api/v1/evidence/...`，包括 `POST /api/v1/evidence/search`。这些接口也接受操作员令牌。导入接口会拒绝只读令牌。
- `EVIDENCE_CURSOR_SIGNING_KEY` 是用于签署证据查询游标的 HMAC 密钥，不能用作 Bearer 令牌。
- `ARCHIVE_ROOT` 指定归档根目录。把 `<repo>/data` 占位符换成可写目录的绝对路径。API 和后台工作进程（worker）必须使用同一目录。暂存时如果发现该目录本身是挂载点，系统会报错 `archive_root_is_unsafe`，请改用挂载点下的子目录。Compose 不读取这项配置。

除 `APP_ENV=test` 外，启动时必须设置 `DATABASE_URL`。`API_TOKEN`、`EVIDENCE_READ_API_TOKEN` 和 `EVIDENCE_CURSOR_SIGNING_KEY` 的值必须各不相同，并且都不能沿用示例中的占位值。具体校验见 `gateway/app/config.py`。

如果用 Docker Compose 启动全部服务，请跳到本节末尾的 Compose 小节。服务启动后，再回到下文导出令牌并检查 API。

在宿主机上运行时，先启动 PostgreSQL，再执行数据库迁移，最后启动 API。请在 `gateway/` 目录下运行以下命令，以便 Alembic 和应用都能读取 `gateway/.env`。

```bash
docker compose up -d db
alembic upgrade head
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

首次发送需要访问数据库的请求前，必须先执行 `alembic upgrade head`。uvicorn 实际监听的地址和端口由命令行参数 `--host` 和 `--port` 决定。应用配置和启动日志中记录的是 `HOST` 和 `PORT` 在 `.env` 中的值。

默认用 `docker compose up -d db` 启动 PostgreSQL 16。如果没有 Docker，也可以使用已有的 PostgreSQL 16 实例。将 `DATABASE_URL` 中的主机、端口、用户名、数据库名和密码换成该实例的连接信息，例如 `postgresql+psycopg://<user>:<password>@<host>:<port>/<db>`。随后照常执行 `alembic upgrade head` 并启动 uvicorn，跳过 `docker compose up -d db`。

API 进程负责接收导入请求，实际导入由 worker 完成。在宿主机上启动 API 时，还需另开一个终端，进入同一个 `gateway/` 目录，激活同一个虚拟环境并启动 worker。只有归档清单已存在且为普通文件，worker 才会领取对应的 `pending` 任务。它还会清理过期的暂存数据。

```bash
cd /path/to/qingyu/gateway
. .venv/bin/activate
python -m app.importers.worker_runtime
```

请让这两个进程保持运行。任务在 worker 领取前会一直处于 `pending` 状态。worker 启动时会补写缺失的归档清单，设置 `IMPORT_WORKER_REPAIR_MANIFESTS=0` 可跳过这一步。它会保留已有的清单文件，只有在 `manifests/<sha256>.json` 存在后才会领取任务。

Gateway 进程会自行读取 `gateway/.env`。下文的 curl 命令从当前 shell 读取令牌。请在运行 curl 的终端中将示例占位值换成配置中的对应值，再导出环境变量。

```bash
export API_TOKEN='the API_TOKEN value from gateway/.env'
export EVIDENCE_READ_API_TOKEN='the EVIDENCE_READ_API_TOKEN value from gateway/.env'
```

检查 API 是否已启动。两个健康检查接口都不需要令牌。`/health` 不访问数据库。`/health/ready` 在 `SELECT 1` 执行成功后返回 200，数据库无响应时返回 503。

```bash
curl -sS http://127.0.0.1:8000/health
curl -sS http://127.0.0.1:8000/health/ready
curl -sS -H "Authorization: Bearer $API_TOKEN" \
  http://127.0.0.1:8000/api/v1/protected-ping
```

`GET /health` 在使用默认 `APP_NAME` 时返回以下内容。

```json
{"status": "ok", "service": "Qingyu Memory Gateway", "version": "0.1.0"}
```

PostgreSQL 正常响应时，`GET /health/ready` 返回以下内容。

```json
{"status": "ready"}
```

携带操作员令牌请求 `GET /api/v1/protected-ping` 时，响应如下。

```json
{"status": "ok"}
```

该接口在操作员令牌缺失或有误时返回 401，响应体为 `{"detail": "Invalid or missing bearer token"}`。

### 使用 Docker Compose 运行全部服务

在 `gateway/` 目录中按前文填好 `.env` 后，运行 `docker compose up -d --build`。Compose 会等待 PostgreSQL 就绪，在应用容器内执行 `alembic upgrade head`，将 API 映射到宿主机的 `127.0.0.1:8000`，并启动 `worker` 服务。worker 和 API 使用同一个镜像，共享 `archive_data` 数据卷。两个服务都设置了 `ARCHIVE_ROOT=/data/archive`。

数据卷挂载在 `/data`。直接把挂载点用作归档根目录会导致暂存失败，报错 `archive_root_is_unsafe`，因此这里使用 `archive` 子目录。镜像会创建 `/data/archive`，并将它的所有者设为 `qingyu` 用户。旧版镜像创建的数据卷在 `/data` 下仍然可写。如果 `/data/archive` 尚不存在，首次导入时会自动创建，无需额外的 Compose 覆盖配置。

归档目录下的 `staging/`、`archive/objects/` 和 `manifests/` 与宿主机上 `ARCHIVE_ROOT` 下的相对路径一致。导入时无需另开终端启动 worker。请让 `DATABASE_URL` 的主机地址保持为 `127.0.0.1`。应用和 worker 服务会自行构造数据库连接 URL，并忽略 `ARCHIVE_ROOT` 在 `.env` 中的设置。为了让密码可以直接用于 URL，`POSTGRES_PASSWORD` 只能包含字母、数字、连字符和下划线。

如果按前文在宿主机上运行 API，`docker compose up -d db` 仍然只启动 PostgreSQL。两种运行方式都可以使用后续各节中的 curl 命令。

## 2. 上传 ChatGPT 导出文件

用 `docker compose up -d --build` 启动 API 时，worker 已经在运行。如果在宿主机上用 uvicorn 启动 API，请先确认 worker 已按第 1 步启动并保持运行。尚未启动时，在另一个终端中运行以下命令。

```bash
python -m app.importers.worker_runtime
```

下方的上传请求返回 202 后，任务会保持 `pending` 状态，直到归档清单写好且 worker 领取任务。如果进程在数据库提交后、清单写入前崩溃，可以让 worker 在下次启动时自动补写清单，也可以手动执行 `python -m scripts.maintenance repair-manifests`。

`POST /api/v1/import/chatgpt` 通过 multipart 表单的 `file` 字段接收 ZIP 文件，成功受理后返回 202。该路由挂载在 `/api/v1` 下，由 `require_token` 校验操作员的 Bearer 令牌。仅提供 `EVIDENCE_READ_API_TOKEN` 无法上传文件。

```bash
import_body=$(curl -sS -X POST http://127.0.0.1:8000/api/v1/import/chatgpt \
  -H "Authorization: Bearer $API_TOKEN" \
  -F "file=@chatgpt-export.zip")
printf '%s\n' "$import_body"
```

202 响应体只有 `import_job_id` 一个字段，不含 `job_id`。

```json
{"import_job_id": "3f9c2a54-8f21-4d1e-9c66-3f6e88a1b2d4"}
```

文件名必须以 `.zip` 结尾，否则返回 415。ZIP 文件大小超过 `IMPORT_UPLOAD_MAX_BYTES` 时返回 413，默认上限为 536870912 字节。检查整个请求大小时，中间件会在该上限之外为 multipart 表单额外预留 1 MiB。可选表单字段 `source_platform` 默认为 `chatgpt`。

## 3. 轮询导入任务

`GET /api/v1/import-jobs/{job_id}` 使用同一个操作员令牌。`{job_id}` 只是路径参数名，值取自第 2 步返回的 202 响应体中的 `import_job_id`。响应体里没有 `job_id` 字段。编写轮询脚本时，请读取 `import_job_id`，不要读取 `job_id`。

```bash
# 202 JSON key is import_job_id, not job_id.
import_job_id=$(printf '%s\n' "$import_body" | python -c 'import json,sys; print(json.load(sys.stdin)["import_job_id"])')
curl -sS -H "Authorization: Bearer $API_TOKEN" \
  "http://127.0.0.1:8000/api/v1/import-jobs/${import_job_id}"
```

下文的示例使用 `import_job_id` 为 `3f9c2a54-8f21-4d1e-9c66-3f6e88a1b2d4` 的任务。将这个 ID 直接填入路径，就可以发出相同的 GET 请求。

```bash
curl -sS -H "Authorization: Bearer $API_TOKEN" \
  http://127.0.0.1:8000/api/v1/import-jobs/3f9c2a54-8f21-4d1e-9c66-3f6e88a1b2d4
```

找不到该 ID 时，接口返回 404，响应体为 `{"detail": "Import Job not found"}`。

刚收到 202、worker 尚未领取任务时，查询接口会返回数据库中保存的任务记录。`progress` 是检查点对象，首个批次提交前为 `{}`。`errors` 对应 `error_summary`，值为字符串或 `null`。`report` 对应 `report_json`，是一个对象，在 worker 完成任务前为 `{}`。

```json
{
  "import_job_id": "3f9c2a54-8f21-4d1e-9c66-3f6e88a1b2d4",
  "status": "pending",
  "result_code": null,
  "error_code": null,
  "progress": {},
  "counts": {"discovered": 0, "imported": 0, "skipped": 0, "failed": 0},
  "errors": null,
  "report": {}
}
```

请持续轮询，直到 `status` 进入终态。根据 `gateway/app/importers/status.py`，`pending` 和 `running` 表示任务尚未结束。终态包括 `completed`、`failed`、`partial` 和 `cancelled`。ChatGPT 导入成功后，任务状态为 `completed`，`result_code` 为 `imported`。

下例中的 ZIP 文件只含一个 `conversations.json`，其中有一段对话和两条新消息。可以通过以下字段了解 `mark_completed` 保存的导入结果。

- `counts` 按消息计数，其中 `imported` 等于 `report.messages.new`。
- `progress` 是随批次一起提交到数据库的检查点。`committed_batches` 是从 1 开始的批次序号，`last_batch_key` 的格式为 `{zip member}:conversation:{index}`。
- `report` 汇总导入记录。它以 `empty_report` 为初始值，先加入解压 ZIP 文件时生成的 `scan` 信息，包括 `file_count`、`total_uncompressed_bytes` 和 ZIP 文件的 `sha256`，再加入 `items`、`imported_messages`、`imported_conversations`、`durable_batches` 和 `durable_counts`。
- 成功时，顶层的 `errors` 保持为 `null`。`report.errors` 则是单独的诊断对象列表。如果官方导出包还包含其他文件，系统会把 `{"type": "unparsed_archive_members", "severity": "info"}` 加入 `report.unknown`，但不会保留处理器在这条提示中给出的 `count`。

```json
{
  "import_job_id": "3f9c2a54-8f21-4d1e-9c66-3f6e88a1b2d4",
  "status": "completed",
  "result_code": "imported",
  "error_code": null,
  "progress": {
    "committed_batches": 1,
    "last_batch_key": "conversations.json:conversation:0"
  },
  "counts": {"discovered": 2, "imported": 2, "skipped": 0, "failed": 0},
  "errors": null,
  "report": {
    "parser": {"name": "chatgpt-export", "version": "1", "detection": "matched"},
    "conversations": {"new": 1, "existing": 0, "changed": 0, "skipped": 0, "failed": 0},
    "messages": {"new": 2, "existing": 0, "changed": 0, "skipped": 0, "failed": 0},
    "revisions": {"new": 2, "existing": 0},
    "attachments": {"available": 0, "missing": 0, "referenced_only": 0, "failed": 0},
    "tree_anomalies": [],
    "unknown": [],
    "errors": [],
    "scan": {
      "file_count": 1,
      "total_uncompressed_bytes": 128,
      "sha256": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"
    },
    "items": {"conversations": 1, "messages": 2},
    "imported_messages": 2,
    "imported_conversations": 1,
    "durable_batches": 1,
    "durable_counts": {
      "discovered_count": 2,
      "imported_count": 2,
      "skipped_count": 0,
      "failed_count": 0
    }
  }
}
```

导入出错时，`status` 为 `failed`。如果出错前已有批次成功提交，状态则为 `partial`。系统会填入 `result_code` 和 `error_code`，并把错误信息字符串写入 `errors`。如果解析器无法识别 ZIP 文件的结构，任务最终状态为 `failed`，`result_code` 为 `unsupported_structure`。

`POST /api/v1/import-jobs/{job_id}/retry` 同样需要操作员令牌。路径中仍应填入 202 响应体里的 `import_job_id`，无需查找 `job_id` 字段。只有 `status` 为 `failed` 或 `partial` 的任务才可以申请重试。重试请求获准后返回 202。

```bash
curl -sS -X POST \
  -H "Authorization: Bearer $API_TOKEN" \
  http://127.0.0.1:8000/api/v1/import-jobs/3f9c2a54-8f21-4d1e-9c66-3f6e88a1b2d4/retry
```

```json
{"import_job_id": "3f9c2a54-8f21-4d1e-9c66-3f6e88a1b2d4", "status": "pending"}
```

如果任务处于其他状态，或者任务状态虽为 `failed` 或 `partial` 但 worker 无法重新处理，接口会返回 409。重试后，继续用原来的 GET 请求轮询。请保持 worker 运行，否则任务会一直处于 `pending` 状态。

## 4. 查询对话观察记录

`GET /api/v1/evidence/conversation-observations` 接受操作员令牌或 `EVIDENCE_READ_API_TOKEN`。只读令牌仅能用于读取证据和导出对话。导入、归档和重试仍需使用 `API_TOKEN`。

```bash
curl -sS -H "Authorization: Bearer $EVIDENCE_READ_API_TOKEN" \
  "http://127.0.0.1:8000/api/v1/evidence/conversation-observations?limit=5"
```

响应模型 `ObservationPage` 禁止附加字段（`extra`）。顶层字段有 `contract_version`、`meaning`、`consistency`、`items`、`next_cursor` 和 `limit`。顶层没有 `kind` 字段。`kind: "conversation-observations"` 只出现在 `next_cursor` 携带的已签名游标中。

`items` 中的每一项都是一个 `ConversationObservationSummary` 对象。对话标题保存在 `observed_title` 中，来源记录的创建时间经归一化后保存在 `normalized_created_at` 中。

`limit` 默认为 50，取值范围为 1 到 100。可选查询参数有 `source_account_id`、`conversation_id` 和 `cursor`。使用 `cursor` 翻页时，请保持获取该游标时的筛选条件不变。响应头中包含 `Cache-Control: private, no-store`。

以下响应示例包含一条记录，所有 ID 均为示例值。分页结果和其中的记录分别符合 `ObservationPage` 和 `ConversationObservationSummary` 的定义。

```json
{
  "contract_version": "evidence-query-v1",
  "meaning": "gateway_recorded_historical_evidence",
  "consistency": "bounded_high_water_enumeration_v1",
  "items": [
    {
      "conversation_observation_id": "8f0a1b2c-3d4e-4f50-a6b7-8c9d0e1f2a3b",
      "import_batch_commit_id": "11111111-2222-4333-8444-555555555555",
      "conversation_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee",
      "source_account_id": "1a2b3c4d-5e6f-4780-91a2-b3c4d5e6f708",
      "archive_object_id": "0f1e2d3c-4b5a-4697-8879-6a5b4c3d2e1f",
      "source_platform": "chatgpt",
      "parser_name": "chatgpt-export",
      "parser_contract_version": "1",
      "committed_at": "2026-09-14T10:22:31Z",
      "observed_at": "2026-09-14T10:22:31Z",
      "observed_title": "Discussion about caching strategies",
      "normalized_created_at": "2026-09-14T10:22:31Z",
      "normalized_updated_at": null,
      "create_time_parse_status": "parsed",
      "update_time_parse_status": "parsed",
      "current_conversation_node_id": "9c8b7a6d-5e4f-4321-80ab-cdef01234567",
      "current_node_status": "resolved",
      "source_observation_fingerprint": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "canonical_fragment_fingerprint": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
      "fragment_fingerprint_version": "canonical-json-v1"
    }
  ],
  "next_cursor": null,
  "limit": 5
}
```

Bearer 令牌缺失或有误时返回 401，响应体为 `{"detail": {"code": "authentication_required"}}`。游标无效时返回 400，响应体为 `{"detail": {"code": "evidence_cursor_invalid"}}`。

当 `next_cursor` 为字符串时，用这个值替换下方的游标占位符，并沿用相同的筛选条件来请求下一页。

```bash
curl -sS -H "Authorization: Bearer $EVIDENCE_READ_API_TOKEN" \
  "http://127.0.0.1:8000/api/v1/evidence/conversation-observations?limit=5&cursor=PASTE_NEXT_CURSOR"
```

打开 `http://127.0.0.1:8000/docs` 即可查看同一进程提供的 OpenAPI 交互文档。

## 5. 搜索消息正文

`POST /api/v1/evidence/search` 按子串搜索已提交的消息正文。该接口只读，不写入数据库。它接受的令牌和 GET 证据接口相同，可以使用 `EVIDENCE_READ_API_TOKEN` 或操作员令牌。

请把搜索词放在 JSON 请求体的 `q` 字段中，不要放在 URL 参数里，也不要把字段名写成 `query`。如果请求体使用 `query`、缺少 `q` 或包含任何未知字段，接口会返回 422，响应体为 `{"detail":{"code":"query_invalid"}}`。错误响应不会回显请求体。访问日志只记录路径，不记录请求体。

`alembic upgrade head` 会创建函数 `public.qingyu_text_bigrams(text)`，并在 `message_revisions.content_text` 上建立 GIN 索引。搜索 `运维` 这样的双字词时，可以用到这个索引。三元组索引则无法加速这种查询。在 `postgres:16` 的 `en_US.utf8` 区域设置下，`ILIKE '%运维%'` 的执行计划会采用顺序扫描。

对于两个字符及以上的搜索词，系统先用二元组索引筛选，再用 `strpos` 确认子串匹配。单字符搜索会被拒绝。搜索结果按关键词子串匹配，不做相似度排名，原有的 `evidence-query-v1` 契约保持不变。

```bash
curl -sS -X POST http://127.0.0.1:8000/api/v1/evidence/search \
  -H "Authorization: Bearer $EVIDENCE_READ_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"q":"运维","limit":20}'
```

`q` 是必填字段。将 `q` 写成 `query` 会触发上文的 422 错误。去掉首尾空白后，`q` 的长度必须为 2–200 个字符。

可选字段包括 `source_platform`、`source_account_id`、`conversation_id`、`from`、`to`、`limit`（1–50，默认 20）和 `cursor`。`from` 和 `to` 必须是带时区的时间戳，查询范围包含两个端点。翻页时，请让 `q` 和各项筛选条件与获取 `cursor` 时保持一致。

令牌缺失或有误时返回 401 `authentication_required`。搜索词只有一个字符时返回 400 `query_too_short`。游标无效时返回 400 `evidence_cursor_invalid`。这些错误响应体均不包含 `q`。响应头中包含 `Cache-Control: private, no-store`。

每条搜索结果都是一条映射节点观察记录，关联到一个已提交的消息修订版本。没有观察记录的修订版本不会出现在结果中。结果按 `normalized_timestamp` 从新到旧排列，时间戳为空的记录排在最后。时间戳相同时，再按映射节点观察记录的 ID 排序。

`score` 表示 `q` 在消息正文中不重叠出现的次数。`match_mode` 为 `bigram`。`snippet` 是首次匹配位置附近的正文片段，最多 200 个字符。要读取完整消息，请用返回的 `conversation_observation_id` 调用 GET 证据接口查询对话节点，再按 `mapping_node_observation_id` 找到对应的节点。

```json
{
  "contract_version": "evidence-search-v1",
  "meaning": "gateway_recorded_historical_evidence",
  "consistency": "keyword_substring_match_v1",
  "items": [
    {
      "conversation_observation_id": "8f0a1b2c-3d4e-4f50-a6b7-8c9d0e1f2a3b",
      "mapping_node_observation_id": "9c8b7a6d-5e4f-4321-80ab-cdef01234567",
      "message_revision_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee",
      "message_observation_id": "11111111-2222-4333-8444-555555555555",
      "conversation_id": "1a2b3c4d-5e6f-4780-91a2-b3c4d5e6f708",
      "source_account_id": "0f1e2d3c-4b5a-4697-8879-6a5b4c3d2e1f",
      "source_platform": "chatgpt",
      "role": "user",
      "normalized_timestamp": "2026-09-14T10:22:31Z",
      "snippet": "数据库运维和备份",
      "score": 1,
      "match_mode": "bigram"
    }
  ],
  "next_cursor": null,
  "limit": 20
}
```

## 6. 追加一条原生消息

`POST /api/v1/ingest/messages` 写入一条消息，沿用 ZIP 文件的归档和导入流程。Gateway 先将请求体保存为规范化的 JSON 归档对象，再创建一个 `ImportJob` 任务，指定解析器为 `qingyu_native`。worker 成功处理任务后，消息就成为可查询的证据。

`POST /api/v1/ingest/messages:batch` 可以在一个任务中写入 1–100 条消息。`POST /api/v1/ingest/conversations` 可以记录一段空对话。`GET /api/v1/ingest/requests/{client_request_id}` 返回当前客户端对应的请求记录。

原生写入使用独立的客户端 Bearer 令牌，不能使用 `API_TOKEN` 或 `EVIDENCE_READ_API_TOKEN`。请按 `INGEST_CLIENTS` 要求的 `client_id:sha256(token)` 格式配置客户端。Gateway 进程保存令牌的哈希值，客户端发送原始令牌。一个客户端可以配置多个哈希值，轮换其中一个令牌时可以保留其他令牌。

运行下方 curl 示例前，请在当前 shell 中把写入令牌变量设为该客户端的原始令牌。

`client_request_id` 是调用方提供的幂等键。重试同一请求时，即使进程已经重启，也要复用原值。Gateway 不会根据请求体生成这个键。

`payload_hash` 只用于检查复用同一 ID 时请求体是否一致。如果同一个 ID 对应的请求体发生了变化，接口会返回 409 `idempotency_key_reused`，不会再创建一个任务。只要换了 `client_request_id`，即使正文完全相同，也会被视为一次新的写入。直接把请求体的哈希值用作 `client_request_id` 会被拒绝。

使用新 ID 发起请求时，如果 worker 尚未完成处理，接口会返回 202，`status` 为 `processing`。处理成功后，接口会返回 200 和证据 ID。用相同的 ID 和请求体再次提交，可以获取同一请求的处理结果。API 本身不执行任务。worker 仍然要等到 `manifests/<sha256>.json` 存在后才会领取任务。

```bash
curl -sS -X POST http://127.0.0.1:8000/api/v1/ingest/messages \
  -H "Authorization: Bearer $INGEST_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"client_request_id":"req-1","source_platform":"cursor","source_conversation_id":"conv-1","message":{"client_message_id":"msg-1","role":"user","content_text":"remember the backup window","content_kind":"conversation_message"}}'
```

`content_kind` 可取 `conversation_message`、`client_generated_summary` 或 `user_note`。摘要的 `role` 不能设为 `user`。读取接口保持不变，GET 接口沿用 `evidence-query-v1`，搜索接口沿用 `evidence-search-v1`。worker 处理完成后就能通过这些接口查询到新记录。每次写入都会追加一条 `append_delta` 观察记录，已有记录保持不变。

## 7. MCP 标准输入输出（stdio）适配器

[`clients/mcp`](../clients/mcp) 作为独立进程运行，提供 `search_evidence`、`read_evidence`、`ingest_message` 和 `ingest_conversation` 四个工具。搜索和读取工具调用证据查询的 HTTP 接口。两个写入工具调用上文的原生写入接口，并保存 `client_request_id` 与 `idempotency_key` 的对应关系。即使进程重启，使用同一幂等键重试也会复用原来的请求 ID。

适配器不监听网络端口，也不会为 Gateway 新增写入路径。环境变量配置和 `python -m qingyu_mcp` 的启动说明见 [clients/mcp/README.md](../clients/mcp/README.md)。
