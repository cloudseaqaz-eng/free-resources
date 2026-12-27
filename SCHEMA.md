# resources.json 字段说明

顶层：

| 字段 | 类型 | 说明 |
|---|---|---|
| schemaVersion | number | 格式版本，当前 2；破坏性变更才递增（v2 起两级分类） |
| updatedAt | string | 数据更新日期，`YYYY-MM-DD` |
| categories | array | 大类定义，见下 |
| items | array | 资源条目 |

categories[] 每个大类：

| 字段 | 类型 | 说明 |
|---|---|---|
| id | string | 大类标识，小写英文+连字符，如 `ai`、`cloud` |
| name | string | 大类名称，如 `AI与模型` |
| description | string | 大类说明一句话 |

当前大类：`ai` AI与模型 / `cloud` 云服务与算力 / `devtools` 开发工具 /
`design` 设计与媒体 / `productivity` 效率办公 / `learning` 学习资源 / `other` 其他。
**新增大类只改这里**：往 `categories` 加一条定义，条目引用新 `id` 即可，
消费方（前端筛选等）应从 `categories` 动态生成，不要写死。

items[] 每条：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| id | string | 是 | 唯一标识，小写英文+连字符，如 `modelscope-amd` |
| name | string | 是 | 资源名称 |
| category | string | 是 | 大类 `id`，必须是顶层 `categories` 中定义的 id |
| tags | string[] | 是 | 自由标签，2-4 个为宜，如 `["GPU","Notebook"]` |
| value | string | 是 | 一句话价值 |
| quota | string | 是 | 额度说明（自由文本，写清数量与周期） |
| deadline | string \| null | 是 | 截止日期 `YYYY-MM-DD`；长期有效填 `null` |
| pending | boolean | 否 | true = 待领取/未开始 |
| url | string | 是 | 官网链接，必须 https |
| steps | string[] | 是 | 领取教程步骤，至少 1 条 |
| note | string | 否 | 注意事项/风险提示 |
