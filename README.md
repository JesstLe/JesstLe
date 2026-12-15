<p align="center">
  <img src="./assets/header.svg" alt="JesstLe — Creator of Naumi Ecosystem" width="100%" />
</p>

<p align="center">
  <a href="#naumi-生态系统全景"><strong>Naumi 生态全景</strong></a> ·
  <a href="#开源与公开项目"><strong>公开项目</strong></a> ·
  <a href="#技术栈与工程理念"><strong>技术栈与理念</strong></a> ·
  <a href="#开源贡献"><strong>开源贡献</strong></a>
</p>

---

## 关于我

你好，我是 **JesstLe（Jessy Le）**，**Naumi 全家桶（Naumi Ecosystem）的发明人与核心架构师**。

我长期专注于 **AI 原生生产力系统、多模型 Agent 运行时、跨平台桌面端与企业级协作中台** 的全栈架构与工程落地。从底层模型网关、Agent 工具锻造、无限可视化创作画布，到多角色生产协作、行级安全隔离数据库与自动化运维底座，我致力于把 AI 能力真正编织进真实业务与团队日常工作流中。

技术栈横跨 **TypeScript / Next.js / Vue 3 / Electron、Python / FastAPI / LiteLLM、Java / Spring Boot 3.4、Rust / Tauri 与 C#**，同时持续向开源 AI 工程工具社区提交问题修复与能力改进。

---

## Naumi 生态系统全景

<p align="center">
  <img src="./assets/naumi-ecosystem.svg" alt="Naumi 全家桶系统架构全景" width="100%" />
</p>

**Naumi 全家桶**是一套面向 AI 时代电商视觉创作、智能体协同与企业经营治理的一体化产品矩阵，围绕「**统一创作 → 统一智能体 → 统一协作 → 统一控制面**」演进：

<table>
  <tr>
    <td width="440" valign="top">
      <h3><a href="https://github.com/JesstLe/naumi">Naumi Visual Studio</a> <sup>Public</sup></h3>
      <p>自托管 <strong>AI 电商视觉创作工作站</strong>。融合商品生图、节点式无限可视化画布、侧边创作 Agent、27 项图像处理与营销工具、精选生图 Skills、批量套图与竞品工作台，打通从提示词到成品素材的一站式生产流。</p>
      <p><code>TypeScript</code> <code>Next.js</code> <code>Canvas</code> <code>Multi-Provider</code></p>
    </td>
    <td width="440" valign="top">
      <h3><a href="https://github.com/JesstLe/NaumiAgent">NaumiAgent</a> <sup>Public</sup></h3>
      <p><strong>多模型 AI Agent 运行时</strong>。基于 LiteLLM 统一路由 OpenAI / Anthropic / Google GenAI 原生协议，内置工具权限与预算控制、SQLite 会话与 Chroma 长期记忆、<code>/goal</code> 持续目标循环及 <code>/forge</code> 自演进工具锻造，支持 Node TUI、Web 与 REST/WebSocket。</p>
      <p><code>Python</code> <code>LiteLLM</code> <code>Node TUI</code> <code>Chroma</code></p>
    </td>
  </tr>
  <tr>
    <td width="440" valign="top">
      <h3><a href="https://github.com/JesstLe/naumi-desktop">Naumi Desktop</a> <sup>Public</sup></h3>
      <p>基于 Agent Harness（<code>dsh</code>）的<strong>跨平台桌面协同工作台</strong>。支持 Windows NSIS 安装器与自动更新、企业中台统一鉴权与模型配额下发、本地工具调用与常驻后台协同，把企业 AI 能力延伸至员工本机桌面。</p>
      <p><code>Electron</code> <code>TypeScript</code> <code>Node.js</code> <code>MCP</code></p>
    </td>
    <td width="440" valign="top">
      <h3><a href="https://github.com/JesstLe/agent-collaboration-guidelines">AGENTS.md 工程规范</a> <sup>Public</sup></h3>
      <p>沉淀自 Naumi 全家桶多 Agent 协作实战的<strong>中文工程交付准则</strong>，涵盖产品设计还原、服务端权限边界、隔离环境验证、不可变审计记录与可回滚交付标准。</p>
      <p><code>AI Engineering</code> <code>Multi-Agent</code> <code>Delivery SOP</code></p>
    </td>
  </tr>
  <tr>
    <td width="440" valign="top">
      <h3>Naumi 协作中心（Design Ops） <sup>Enterprise</sup></h3>
      <p>面向运营与设计团队的<strong>需求、派单、制作与验收工作区</strong>。支持组织级 RBAC 与细粒度数据范围隔离、接单与独立开工计时、不可变版本交付、专业审核与业务验收分离、数字员工桥接及 S3/NAS 媒体分级存储。</p>
      <p><code>Next.js 16</code> <code>PostgreSQL RLS</code> <code>S3 / NAS</code></p>
    </td>
    <td width="440" valign="top">
      <h3>Naumi 企业中台 &amp; 数据底座 <sup>Enterprise</sup></h3>
      <p><strong>多渠道电商经营与 AI 生态控制面</strong>。集成多维数据权限（<code>@MallDataScope</code>）、经营驾驶舱与 AI 每日简报、供应链履约与 ERP 数据管道、企业知识库 SOP、AI 积分账本、New API 聚合网关、<code>naumi-pat</code> 开放工具网关与 AES-256-GCM 零明文运维底座。</p>
      <p><code>Spring Boot 3.4</code> <code>Vue 3</code> <code>Redis</code> <code>WebSocket</code></p>
    </td>
  </tr>
</table>

---

## 技术栈与工程理念

| 领域 | 核心技术与实践 |
|---|---|
| **AI & Agent 系统** | 多协议模型路由（OpenAI / Anthropic / Gemini）、New API 聚合与梯度计费、MCP / Harness 工具编排、RAG & 长期记忆、多 Agent 并行交付 |
| **全栈应用架构** | TypeScript、Next.js、React、Vue 3、Spring Boot 3.4 (JDK 21)、Python / FastAPI、Electron / Tauri v2、Rust、C# |
| **数据安全与一致性** | PostgreSQL 行级隔离（RLS）、事务 + 乐观锁 revision + 幂等回执、不可变审核/交付历史、AES-256-GCM 零明文密钥治理 |
| **交付与运维底座** | Docker 多阶段隔离构建、蓝绿切流与独立回退槽位、S3 / NAS 冷热分级归档校验、端到端浏览器与隔离库自动化回归 |

---

## 开源与公开项目

除 Naumi 生态外，我也在 GitHub 维护多个桌面工具、知识管理与业务系统公开仓库：

<table>
  <tr>
    <td width="290" valign="top">
      <h4><a href="https://github.com/JesstLe/OpenKnowledge">OpenKnowledge</a></h4>
      <p>本地智能知识管理助手，整合文档管理、语义搜索与 RAG 问答。</p>
      <p><code>Next.js</code> <code>FastAPI</code> <code>PostgreSQL</code></p>
    </td>
    <td width="290" valign="top">
      <h4><a href="https://github.com/JesstLe/Task_NeXus_Pro">Task_NeXus_Pro</a></h4>
      <p>基于 Tauri v2 的桌面性能优化工具，覆盖 CPU 调度、进程管理与内存优化。</p>
      <p><code>Tauri v2</code> <code>React</code> <code>Rust</code></p>
    </td>
    <td width="290" valign="top">
      <h4><a href="https://github.com/JesstLe/erp">erp</a></h4>
      <p>面向门店经营的通用 ERP 系统，涵盖会员、预约排班、收银与经营报表。</p>
      <p><code>C#</code> <code>ERP</code></p>
    </td>
  </tr>
</table>

---

## 开源贡献

持续参与外部开源生态的问题修复与回归验证，以下为五项代表贡献（**2 项已合并**）：

- **[t3code #21654](https://github.com/pingdotgg/t3code/pull/21654)（已合并）** — 针对 eCryptfs 的 143 字节文件名限制，对超长 ID 采用 SHA-256 摘要标识并兼容旧历史迁移；新增 11 个回归用例，终端管理模块 109 项测试通过。
- **[ECDICT #149](https://github.com/skywind3000/ECDICT/pull/149)（已合并）** — 修复 Python 3 导出 StarDict 时的 `str`/`bytes` 类型错误，补充空词典与多语言导出测试；回归覆盖 Python 2.7 / 3.12 / 3.14。
- **[Qwen Code #16115](https://github.com/QwenLM/qwen-code/pull/16115)（已提交）** — 修复多图片路径粘贴时错误合并的问题，支持独立引号与转义空格；新增 21 项回归测试，输入组件 291 项测试通过。
- **[Google harness2 #164](https://github.com/google-research/harness2/pull/164)（已提交）** — 在 Hook 配置校验阶段拦截非字符串 matcher，防止整份 Hook 文件被静默忽略，补充无效/有效/混合分组回归测试。
- **[new-api #7466](https://github.com/QuantumNous/new-api/pull/7466)（已关闭）** — 为密码注册增加独立的按 IP 限流预算，兼容 Redis 与内存路径，超限返回 `HTTP 429` 与 `Retry-After`。
