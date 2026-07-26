# AI 民生百事通数据库表设计与 API 清单

> 版本：v1.0
> 日期：2026-07-26
> 适用阶段：MVP

## 1. 文档目标

本文档用于明确第一版 MVP 的数据库设计、核心数据对象、表结构建议、索引策略与 API 清单，作为后端开发、前后端联调和任务拆分依据。

## 2. 设计原则

### 2.1 数据设计原则

- 先满足 MVP，避免过度设计
- 所有面向前端的结果结构尽量稳定
- 让高频模板、AI 输出和结果卡片之间边界清晰
- 为后续地区化、RAG 和运营管理预留扩展字段

### 2.2 API 设计原则

- 接口尽量围绕业务能力组织，而不是围绕数据库表组织
- 返回结构尽量统一
- 优先保证前端能稳定渲染结构化办事结果
- 接口从第一版开始保留版本前缀

## 3. 建议数据库

- 主数据库：MySQL 8.x
- 字符集：`utf8mb4`
- 时间字段统一使用 `datetime`
- 主键统一使用 `bigint` 或 `char(36)`，第一版推荐 `bigint`

## 4. 核心实体关系

第一版核心实体包括：

1. 用户
2. 咨询会话
3. 咨询消息
4. 办事结果卡片
5. 高频事项模板
6. 模板分类
7. 上传文件
8. 操作日志

关系建议：

- 一个用户可以有多个咨询会话
- 一个咨询会话可以包含多条咨询消息
- 一个咨询会话可以生成多个结果卡片版本
- 一个结果卡片可以关联一条模板记录或一条上传文件记录

## 5. 表结构设计

### 5.1 `users` 用户表

用途：

- 保存微信用户基础身份标识和最小必要信息

字段建议：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| id | bigint PK | 用户主键 |
| open_id | varchar(64) | 微信用户唯一标识 |
| union_id | varchar(64) null | 微信开放平台统一标识 |
| nickname | varchar(64) null | 用户昵称 |
| avatar_url | varchar(255) null | 头像地址 |
| mobile_masked | varchar(32) null | 脱敏手机号 |
| status | tinyint | 状态，1 启用，0 禁用 |
| last_login_at | datetime null | 最近登录时间 |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

索引建议：

- 唯一索引：`uk_open_id`
- 普通索引：`idx_last_login_at`

### 5.2 `consultation_sessions` 咨询会话表

用途：

- 记录一次完整咨询链路

字段建议：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| id | bigint PK | 会话主键 |
| user_id | bigint | 用户 ID |
| source_type | varchar(32) | 来源类型，`chat`、`upload`、`template` |
| category_code | varchar(64) null | 识别到的事项分类 |
| title | varchar(128) null | 会话标题 |
| status | varchar(32) | `processing`、`completed`、`failed` |
| latest_result_card_id | bigint null | 最新结果卡片 ID |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

索引建议：

- `idx_user_id_created_at`
- `idx_category_code`
- `idx_status`

### 5.3 `consultation_messages` 咨询消息表

用途：

- 记录用户输入和系统回复内容

字段建议：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| id | bigint PK | 消息主键 |
| session_id | bigint | 会话 ID |
| role | varchar(32) | `user`、`assistant`、`system` |
| content_text | text | 文本内容 |
| content_type | varchar(32) | `text`、`json`、`image`、`file` |
| model_name | varchar(64) null | 使用的模型名称 |
| prompt_version | varchar(32) null | 提示词版本 |
| raw_payload | json null | 原始扩展内容 |
| created_at | datetime | 创建时间 |

索引建议：

- `idx_session_id_created_at`
- `idx_role`

### 5.4 `result_cards` 办事结果卡片表

用途：

- 保存结构化办事结果，供结果页、历史页和转发能力复用

字段建议：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| id | bigint PK | 结果卡片主键 |
| session_id | bigint | 会话 ID |
| user_id | bigint | 用户 ID |
| template_id | bigint null | 命中的模板 ID |
| source_file_id | bigint null | 来源文件 ID |
| category_code | varchar(64) | 事项分类 |
| title | varchar(128) | 卡片标题 |
| summary | text | 一句话结论 |
| applicable | text null | 是否适用说明 |
| conditions_json | json null | 适用条件 |
| materials_json | json null | 材料清单 |
| steps_json | json null | 办理步骤 |
| warnings_json | json null | 注意事项 |
| official_hint | text null | 官方口径提示 |
| source_mode | varchar(32) | `template`、`ai`、`mixed` |
| share_token | varchar(64) null | 分享标识 |
| version_no | int | 版本号 |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

索引建议：

- `idx_user_id_created_at`
- `idx_session_id`
- `idx_template_id`
- `idx_category_code`
- `uk_share_token`

### 5.5 `template_categories` 模板分类表

用途：

- 维护高频事项分类

字段建议：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| id | bigint PK | 分类主键 |
| code | varchar(64) | 分类编码 |
| name | varchar(64) | 分类名称 |
| sort_no | int | 排序 |
| status | tinyint | 状态 |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

索引建议：

- `uk_code`

### 5.6 `templates` 高频事项模板表

用途：

- 保存医保、社保、老年服务、补贴申请等高频事项模板

字段建议：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| id | bigint PK | 模板主键 |
| category_id | bigint | 分类 ID |
| category_code | varchar(64) | 分类编码 |
| template_code | varchar(64) | 模板编码 |
| title | varchar(128) | 模板标题 |
| aliases_json | json null | 同义问法 |
| applicable_desc | text null | 适用对象说明 |
| conditions_json | json null | 适用条件 |
| materials_json | json null | 材料清单 |
| steps_json | json null | 办理步骤 |
| warnings_json | json null | 注意事项 |
| official_hint | text null | 官方提示 |
| region_scope | varchar(32) | `national`、`generic-local` |
| status | tinyint | 1 上线，0 下线 |
| version_no | int | 模板版本 |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

索引建议：

- `uk_template_code`
- `idx_category_code_status`

### 5.7 `uploaded_files` 上传文件表

用途：

- 保存用户上传图片和文档的元数据

字段建议：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| id | bigint PK | 文件主键 |
| user_id | bigint | 用户 ID |
| session_id | bigint null | 会话 ID |
| file_name | varchar(255) | 文件名 |
| file_type | varchar(32) | `image`、`pdf`、`doc` |
| mime_type | varchar(128) | MIME 类型 |
| file_size | bigint | 文件大小 |
| storage_key | varchar(255) | 对象存储路径 |
| storage_url | varchar(512) | 访问地址或内部地址 |
| parse_status | varchar(32) | `pending`、`processing`、`completed`、`failed` |
| extracted_text | longtext null | 解析文本 |
| parse_error_msg | varchar(255) null | 解析错误信息 |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

索引建议：

- `idx_user_id_created_at`
- `idx_session_id`
- `idx_parse_status`

### 5.8 `operation_logs` 操作日志表

用途：

- 记录关键业务动作，方便排查问题

字段建议：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| id | bigint PK | 日志主键 |
| user_id | bigint null | 用户 ID |
| session_id | bigint null | 会话 ID |
| action_type | varchar(64) | 操作类型 |
| request_id | varchar(64) null | 请求追踪 ID |
| action_payload | json null | 关键动作内容 |
| result_status | varchar(32) | 结果状态 |
| created_at | datetime | 创建时间 |

索引建议：

- `idx_user_id`
- `idx_session_id`
- `idx_action_type_created_at`

## 6. 推荐状态枚举

### 6.1 会话状态

- `processing`
- `completed`
- `failed`

### 6.2 文件解析状态

- `pending`
- `processing`
- `completed`
- `failed`

### 6.3 结果来源模式

- `template`
- `ai`
- `mixed`

## 7. JSON 字段结构建议

### 7.1 `materials_json`

```json
[
  {
    "name": "身份证",
    "required": true,
    "remark": "通常需要原件或复印件"
  }
]
```

### 7.2 `steps_json`

```json
[
  {
    "step_no": 1,
    "title": "确认申请条件",
    "content": "先确认年龄、户籍或社保条件是否满足"
  }
]
```

### 7.3 `warnings_json`

```json
[
  {
    "level": "medium",
    "content": "不同地区要求可能不同，请以当地官方口径为准"
  }
]
```

## 8. API 基础约定

### 8.1 版本前缀

建议使用：

- `/api/v1`

### 8.1.1 命名风格约定

- 数据库字段使用 `snake_case`
- API 返回字段使用 `camelCase`
- 后端在 DTO/Assembler 层完成命名转换

例如：

- 数据库字段：`official_hint`
- API 字段：`officialHint`

### 8.2 响应结构

建议统一响应：

```json
{
  "code": 0,
  "message": "ok",
  "data": {}
}
```

错误示例：

```json
{
  "code": 4001,
  "message": "文件类型不支持",
  "data": null
}
```

对于结果卡片类接口，`data` 中建议统一返回以下结构：

```json
{
  "id": 2001,
  "categoryCode": "elder_service",
  "title": "高龄补贴申请",
  "summary": "你可以先确认年龄和户籍条件，再准备身份证明材料",
  "applicable": "如满足当地年龄和户籍要求，通常可以申请",
  "conditions": [],
  "materials": [],
  "steps": [],
  "warnings": [],
  "officialHint": "正式办理请以当地官方要求为准"
}
```

### 8.3 鉴权建议

第一版采用微信登录态换取服务端 token。

请求头建议：

- `Authorization: Bearer <token>`

## 9. API 清单

### 9.1 鉴权模块

#### `POST /api/v1/auth/wx-login`

用途：

- 使用微信登录凭证换取服务端 token

请求体建议：

```json
{
  "code": "wx_login_code"
}
```

返回：

```json
{
  "token": "jwt-token",
  "user": {
    "id": 1,
    "nickname": "张三"
  }
}
```

### 9.2 首页模块

#### `GET /api/v1/home/overview`

用途：

- 获取首页所需聚合信息

返回建议包含：

- 热门问题
- 高频事项分类
- 最近查看记录

### 9.3 问答模块

#### `POST /api/v1/consultations`

用途：

- 发起一次问答咨询

请求体建议：

```json
{
  "question": "异地医保备案怎么办",
  "sourceType": "chat"
}
```

返回建议：

- 会话信息
- 结果卡片摘要
- 完整结果卡片 ID

#### `GET /api/v1/consultations/{sessionId}`

用途：

- 获取会话详情和消息记录

#### `POST /api/v1/consultations/{sessionId}/messages`

用途：

- 在已有会话中继续提问

请求体建议：

```json
{
  "question": "是帮我父亲咨询的，他今年 82 岁"
}
```

### 9.4 上传解读模块

#### `POST /api/v1/files/upload`

用途：

- 上传图片或文档

返回建议：

- 文件 ID
- 文件预览信息

#### `POST /api/v1/consultations/upload-analysis`

用途：

- 基于上传文件发起解读

请求体建议：

```json
{
  "fileId": 1001,
  "question": "请帮我看看这个通知和我有没有关系"
}
```

返回建议：

- 会话 ID
- 结果卡片摘要
- 结果卡片 ID

### 9.5 高频事项模块

#### `GET /api/v1/categories`

用途：

- 获取高频事项分类列表

#### `GET /api/v1/categories/{categoryCode}/templates`

用途：

- 获取某一分类下的事项模板列表

#### `GET /api/v1/templates/{templateCode}`

用途：

- 获取某个事项模板详情

#### `POST /api/v1/templates/{templateCode}/consult`

用途：

- 基于指定模板快速发起咨询

### 9.6 结果卡片模块

#### `GET /api/v1/result-cards/{resultCardId}`

用途：

- 获取完整办事结果详情

#### `POST /api/v1/result-cards/{resultCardId}/share`

用途：

- 生成分享标识或分享链接

#### `GET /api/v1/result-cards/share/{shareToken}`

用途：

- 获取分享结果卡片内容

### 9.7 历史记录模块

#### `GET /api/v1/history`

用途：

- 获取当前用户历史咨询记录

查询参数建议：

- `pageNo`
- `pageSize`
- `keyword`

#### `DELETE /api/v1/history/{sessionId}`

用途：

- 删除单条历史记录

## 10. MVP 必做接口

如果第一版要优先跑通主链路，至少要先完成以下接口：

1. `POST /api/v1/auth/wx-login`
2. `GET /api/v1/home/overview`
3. `POST /api/v1/consultations`
4. `POST /api/v1/files/upload`
5. `POST /api/v1/consultations/upload-analysis`
6. `GET /api/v1/result-cards/{resultCardId}`
7. `GET /api/v1/categories`
8. `GET /api/v1/categories/{categoryCode}/templates`
9. `GET /api/v1/history`

## 11. 后续扩展预留

为避免后期返工，建议从第一版开始预留以下能力：

- 分类编码统一使用稳定字符串，不直接依赖页面文案
- 结果卡片与会话分离，便于一个会话生成多个版本结果
- 模板与 AI 结果结构统一，方便未来接 RAG 或运营后台
- API 从第一版即带版本前缀，避免后续升级影响客户端
- 上传文件、会话、结果卡片使用独立表，不把所有信息混在消息表中

## 12. 当前结论

第一版数据库和 API 设计的重点，不是把所有未来场景都做完，而是先把“用户 -> 咨询会话 -> 结构化结果卡片 -> 历史回看”的主链路设计稳定。只要这条链路稳定，后续接地区化策略、知识库、管理后台时，基本都能平滑扩展。
