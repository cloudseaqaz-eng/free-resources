# 免费资源汇总 · Free Resources

持续更新的免费资源清单，不限 AI：AI 与模型、云服务与算力、开发工具、设计与媒体、
效率办公、学习资源……附领取教程。数据文件 [`resources.json`](./resources.json)，
任何网站/App 都可以直接读取使用（注明出处即可）。

## 分类体系（两级）

- **大类 `category`**：顶层 `categories` 数组定义（`id` / `name` / `description`），
  条目只引用大类 `id`。当前大类：`ai` AI与模型、`cloud` 云服务与算力、
  `devtools` 开发工具、`design` 设计与媒体、`productivity` 效率办公、
  `learning` 学习资源、`other` 其他。
- **标签 `tags`**：自由标签数组，细粒度描述（如 `GPU`、`数据库`、`视频剪辑`），
  不用预先定义，随条目自由添加。

以后出现新类型资源，**只在顶层 `categories` 里加一个大类定义**即可，
前端筛选应从 `categories` 动态生成，不要写死分类列表。

## 数据格式

```json
{
  "schemaVersion": 2,
  "updatedAt": "2026-12-27",
  "categories": [
    { "id": "ai", "name": "AI与模型", "description": "大模型 API、AI 工具额度、Agent 相关服务" }
  ],
  "items": [
    { "id": "...", "name": "...", "category": "ai", "tags": ["大模型"], "...": "..." }
  ]
}
```

字段说明见 [`SCHEMA.md`](./SCHEMA.md)，机器可读校验见 [`schema.json`](./schema.json)。

## 如何使用

直接 fetch raw 文件即可（仓库公开后）：

```
https://raw.githubusercontent.com/<owner>/free-resources/main/resources.json
```

国内访问不稳时可用 jsDelivr CDN 转发：
`https://cdn.jsdelivr.net/gh/<owner>/free-resources@main/resources.json`

建议：请求超时 3 秒、校验字段、失败时回落本地缓存，避免数据源异常影响你的页面。

## 如何贡献

欢迎 PR 新增/修正资源，提交前请确认：

1. 资源真实可领，附官网链接；只收官方免费活动/免费层，不收破解、盗版、刷量、绕过风控的方法
2. 写清额度、截止时间（长期有效填 `null`）、领取步骤
3. `category` 填已有大类 `id`；确实没有合适大类时，在顶层 `categories` 新增大类（id 小写英文+连字符），并在 PR 里说明
4. `tags` 自由填写，2-4 个为宜
5. 教程只写通用步骤，不含任何账号、密钥、邀请码刷量内容
6. 过期资源不要删，改 `deadline` 即可，前端会自动置灰
7. `id` 用小写英文+连字符，全局唯一；改完同步更新 `updatedAt`

## 免责声明

本仓库只做信息整理，不代领、不担保、不收款。免费额度与活动规则以各官网为准，
可能随时调整或结束；领取前请核对官网最新说明。因使用第三方服务产生的任何问题，
与本仓库维护者无关。商标与名称归各权利方所有。
