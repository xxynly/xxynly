# Security Engineering Notes

**Enterprise Security Engineer | Endpoint Security & Security Operations**
**企业安全工程师｜终端安全与安全运营**

> 本主页仅展示个人技术方向与公开代码实践，不包含姓名、联系方式、任职单位及其他个人信息。
> This profile covers technical focus and public side projects only — no personal identity, contact details, or employer information.

---

## Focus / 技术方向

| Area / 方向 | Keywords / 关键词 |
| --- | --- |
| Endpoint Security / 终端安全 | EDR、NAC、DLP、Windows 基线、信创环境安全适配、客户端规模化迁移 |
| Security Operations / 安全运营 | Splunk、SPL、Logstash、Suricata、流量行为基线、告警降噪、应急响应 |
| Engineering / 开发与自动化 | Python、Go、TypeScript、Cloudflare Workers、云 API 集成、日志采集与处理 |
| Interests / 个人兴趣 | MCP / Agent 工具链、AI 辅助告警研判、边缘计算与零运维部署 |

---

## Selected Projects / 精选项目

> 以下为个人业余项目，用于实践工程设计与自动化工具开发；不包含任何工作单位的内部代码、日志、拓扑或数据。
> Personal side projects for engineering practice. No employer code, logs, or internal data are published here.

### [cf-agent-memory](https://github.com/xxynly/cf-agent-memory)
A zero-ops, MCP-native long-term memory service for AI agents on Cloudflare Workers. Combines D1 full-text search and Vectorize semantic recall with RRF fusion and time decay, plus an LLM proxy with memory/skill injection and a Web panel.
跑在 Cloudflare 免费额度上的个人 Agent 长期记忆服务：MCP 原生接入，D1 + Vectorize 语义与关键词混合召回（RRF 融合 + 时间加权），附代理注入、技能库与 Web 面板，零服务器运维。

`TypeScript` · `Cloudflare Workers` · `D1` · `Vectorize` · `MCP`

### [edgeever-plugin-github-sync](https://github.com/xxynly/edgeever-plugin-github-sync)
Event-driven EdgeEver plugin that syncs notes to GitHub as Markdown, with content-hash deduplication, quiet-period batching, and serialized writes to avoid conflicts.
EdgeEver 笔记插件：保存后事件驱动同步 Markdown 到 GitHub，通过 `contentHash` 去重、静默期合并提交与串行写队列避免冲突。

`JavaScript` · `GitHub Contents API` · `Plugin`

### [starter-kit](https://github.com/xxynly/starter-kit) · [hblog](https://github.com/xxynly/hblog)
基于 [Hashnode/starter-kit](https://github.com/Hashnode/starter-kit) 的二次开发与定制博客：`starter-kit` 扩展了归档、搜索、专题、标签与 About 页面，更新 GraphQL Schema 并定制主题；`hblog` 在此基础上面向实际部署增加阅读进度条、OG 图片优化、AdSense 与样式改造。
*Customized Hashnode Headless CMS blogs: added archive / search / series / tags / About pages, GraphQL codegen and theme work (`starter-kit`), plus reading progress, OG image improvements and deployment polish (`hblog`).*

`Next.js` · `TypeScript` · `GraphQL` · `Tailwind CSS`

---

*本账号中的其他公开仓库为技术调研、fork 或模板部署归档，均已标注为 Archived，不代表原创项目。*
*Other public repositories here are research forks or template deployments and are archived for clarity.*
