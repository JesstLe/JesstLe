<p align="center">
  <img src="./assets/header.svg" alt="JesstLe — AI Agent Systems, Local LLM Inference &amp; Naumi Ecosystem" width="100%" />
</p>

<p align="center">
  <a href="#本地推理与量化实验"><strong>本地推理与基准</strong></a> ·
  <a href="#agent-系统与-naumi-生态"><strong>Agent 与 Naumi 生态</strong></a> ·
  <a href="#开源贡献"><strong>开源贡献</strong></a> ·
  <a href="#技术栈与工程能力"><strong>技术栈</strong></a> ·
  <a href="#其他公开项目"><strong>其他公开项目</strong></a>
</p>

---

## 关于我

你好，我是 **JesstLe（Jessy Le）**，长期专注于 **AI Agent 运行时、Computer Use / 浏览器自动化、本地量化推理与前沿系统原型开发**，也是 **Naumi 生态** 的核心架构师。

我习惯直接从英文源码、运行日志和受控实验切入技术问题：拆解主流编程 Agent 的上下文与工具执行机制，在 **2× NVIDIA DGX Spark（GB10）** 实机上复现与调优前沿量化推理框架并沉淀可复现基准，并持续向外部开源生态提交带回归测试的最小可验证修复。

---

## 本地推理与量化实验

### [dsv41-flash-1214-dgx-spark-recipe](https://github.com/JesstLe/dsv41-flash-1214-dgx-spark-recipe) <sup>Public</sup>

基于 **2× NVIDIA DGX Spark（GB10，128 GB 统一内存 × 2，双轨 200GbE ConnectX-7 RoCEv2）** 与 TensorFold（Zig + CUDA `sm_121`），对 **DeepSeek-V4.1-Flash-1214（EXL3 `2.92 bpw`，1M 上下文 / 1.5M KV 池 / 4 并发）** 完成的实战部署、驱动升级、双协议网关与可复现压测配方：

| 测试项（`2× GB10`, `PARALLEL=4`） | 升级前（`580.x`） | 升级后（**`595.112.07`**） | 提升幅度 |
|---|---:|---:|---:|
| **单路 Decode（`T=0`）** | `43.2 tok/s` | **`61.2 tok/s`** | **+41.7%** |
| **代码生成（`C=1, T=0.7, 768 tok`）** | `90.9 tok/s`（`465 ms`） | **`104.6 tok/s`**（**`321 ms`**） | **+15.1%** |
| **Prefill 2K** | `1,835.5 tok/s` | **`2,365.5 tok/s`** | **+28.9%** |
| **4 并发总吞吐（`thinking OFF / ON`）** | `119.4 / 114.2 tok/s` | **`131.0 / 126.3 tok/s`** | **+9.7% / +10.6%** |

- **系统层排错与加速**：解决 Secure Boot 阻断 DKMS 无签名驱动问题（Canonical 签名预编译模块 + 双机锁频 `0,2200`）；编写 ModelScope 8 线程断点续传 + SHA-256 校验脚本拉取 203 GB Engram 分片，实测稳跑 **`71 MB/s`（提速 ~390×）**。
- **长上下文 OOM 根因定位**：排查 `75K+` 会话下 Head 节点桌面服务造成 `2.5–3 GiB` 内存偏斜引发 `memguard` `exit 137` 的故障，设计 `VISION_ON_WORKER=auto` 动态调度至 Worker 并兼容上游 `v1.5.2` 空闲卸载（向 [MiaAI-Lab #275](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/275) / [#313](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/313) 提交并跟进评审迭代）。
- **协议网关与 Agent 接入**：编写 OpenAI + Anthropic `/v1/messages` 双协议别名网关（单 Key 并发限流、内部元数据剥离、JSONL 审计），打通 T3 Code / Claude Code 原生 `adaptive` 思考强度下拉控制与工具调用。

---

## Agent 系统与 Naumi 生态

围绕「**多协议 Agent 运行时 → 桌面 Harness → 协作工程规范 → 视觉创作工作站**」构建的公开仓库矩阵：

<table>
  <tr>
    <td width="440" valign="top">
      <h3><a href="https://github.com/JesstLe/NaumiAgent">NaumiAgent</a> <sup>Public</sup></h3>
      <p><strong>多模型本地 AI Agent 运行时</strong>。原生适配 OpenAI Chat/Responses、Anthropic Messages 与 Google GenAI 协议，内置 <code>naumi doctor --live</code> 分层诊断、统一工具权限与预算控制、SQLite 会话与 Chroma 长期记忆、上下文压缩、<code>/runtime</code> 运行态面板及 <code>/goal</code> / <code>/evolution</code> / <code>/forge</code> 自演进闭环。</p>
      <p><code>Python</code> <code>LiteLLM</code> <code>Node TUI</code> <code>SQLite</code> <code>Chroma</code></p>
    </td>
    <td width="440" valign="top">
      <h3><a href="https://github.com/JesstLe/naumi-desktop">Naumi Desktop</a> <sup>Public</sup></h3>
      <p>基于官方 <code>deepseek-ai/deepseek-harness</code> 二次开发的<strong>跨平台桌面协同工作台</strong>。支持 Bot 群聊、历史检索、跨会话任务交接、企业中台统一鉴权与模型配额下发、Windows NSIS 安装器与自动更新。</p>
      <p><code>Electron</code> <code>TypeScript</code> <code>Node.js</code> <code>DeepSeek Harness</code></p>
    </td>
  </tr>
  <tr>
    <td width="440" valign="top">
      <h3><a href="https://github.com/JesstLe/agent-collaboration-guidelines">AGENTS.md 工程规范</a> <sup>Public</sup></h3>
      <p>沉淀自多 Agent 并行实战的<strong>中文工程协作与交付准则</strong>（CC BY 4.0），覆盖任务拆解、Git worktree 隔离、单一真相源、分级验证证据与可回滚交付标准。</p>
      <p><code>AI Engineering</code> <code>Multi-Agent</code> <code>AGENTS.md</code></p>
    </td>
    <td width="440" valign="top">
      <h3><a href="https://github.com/JesstLe/naumi">Naumi Visual Studio</a> <sup>Public</sup></h3>
      <p>自托管 <strong>AI 视觉创作工作站与节点式无限画布</strong>（<a href="https://naumi.top">naumi.top</a>）。采用 PostgreSQL 持久化队列（租约/心跳/行锁/事务内令牌防失权 Worker 写回）与分层 Agent 安全边界（会话归属、工具白名单、Zod 校验与出站网络限制）。</p>
      <p><code>TypeScript</code> <code>Next.js</code> <code>React Flow</code> <code>PostgreSQL</code></p>
    </td>
  </tr>
</table>

<details>
<summary><b>展开查看 Naumi 全家桶企业级架构全景（含私有协作中心与企业中台）</b></summary>
<br />
<p align="center">
  <img src="./assets/naumi-ecosystem.svg" alt="Naumi 全家桶系统架构全景" width="100%" />
</p>
</details>

---

## 开源贡献

习惯从英文源码、Issue 与测试套件定位根因并提交带回归测试的最小修复（已合并 **2 项**，审核中 **2 项**）：

- **[pingdotgg/t3code #21654](https://github.com/pingdotgg/t3code/pull/21654)（已合并）** — 定位超长 delegated thread ID 触及 eCryptfs 143 字节文件名上限导致 worktree 初始化失败的问题，采用 SHA-256 摘要映射并兼容旧历史迁移；新增 11 个回归用例，终端管理模块 109 项测试通过。
- **[skywind3000/ECDICT #149](https://github.com/skywind3000/ECDICT/pull/149)（已合并）** — 修复 Python 3 导出 StarDict `.ifo` 二进制流时的 `str`/`bytes` 类型报错，补充空词典与多语言回归测试，覆盖 Python 2.7 / 3.12 / 3.14。
- **[google-research/harness2 #164](https://github.com/google-research/harness2/pull/164)（审核中）** — 对照 Codex `0.144.6` Rust 源码 `MatcherGroup.matcher` 定义，在 Hook 配置校验阶段拦截非字符串 matcher，防止整份 Hook 文件被静默忽略并补齐回归测试。
- **[linyqh/NarratoAI #288](https://github.com/linyqh/NarratoAI/pull/288)（审核中）** — 定位无 BOM UTF-16LE 字幕被误判为 UTF-8 导致静默乱码覆盖的根因，重构编码探测与回归校验。
- **上游排错与跟进记录**：[MiaAI-Lab #275](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/275) / [#313](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/313)（双 DGX Spark 长上下文显存偏斜 `VISION_ON_WORKER=auto`）、[QwenLM/qwen-code #16115](https://github.com/QwenLM/qwen-code/pull/16115)（终端多图片路径粘贴修复与 21 项回归测试）。

---

## 技术栈与工程能力

| 领域 | 核心技术与实践 |
|---|---|
| **AI Agent 与协议** | Claude Code / Codex / Cursor / OpenCode 源码与机制拆解、OpenAI / Anthropic / Gemini 原生协议路由、MCP Server、SessionStart Hooks、上下文压缩、记忆与多 Agent 并行编排 |
| **本地推理与底层系统** | 2× NVIDIA DGX Spark（GB10）实机部署、EXL3 / FITQ 2.0 量化实验、TensorFold（CUDA `sm_121`）调优、Linux 驱动与内存排错、可复现单流/并发吞吐评测、Rust / Windows API |
| **浏览器自动化与全栈** | Playwright、Chrome DevTools Protocol (CDP)、Set-of-Mark 与 Accessibility Tree 交互、Python（FastAPI / asyncio）、TypeScript（Next.js / React / Node.js / Electron）、Go |
| **数据一致性与交付** | PostgreSQL（RLS / 行锁 / 租约队列）、Redis / Celery、SQLite / Chroma、Docker 多阶段构建与蓝绿回退、隔离环境自动化回归 |

---

## 其他公开项目

<table>
  <tr>
    <td width="290" valign="top">
      <h4><a href="https://github.com/JesstLe/Task_NeXus_Pro">Task_NeXus_Pro</a></h4>
      <p>基于 Tauri v2 + Rust 的 Windows 进程与 CPU 拓扑调度工具，支持大小核/X3D 亲和性与工作集内存优化。</p>
      <p><code>Tauri v2</code> <code>Rust</code> <code>Windows API</code></p>
    </td>
    <td width="290" valign="top">
      <h4><a href="https://github.com/JesstLe/OpenSynapse">OpenSynapse</a></h4>
      <p>多模型 AI 知识复利系统，整合墨墨 SSP-MMC 间隔重复算法、D3.js 知识图谱与 CLI 工作流。</p>
      <p><code>React 19</code> <code>TypeScript</code> <code>PostgreSQL</code></p>
    </td>
    <td width="290" valign="top">
      <h4><a href="https://github.com/JesstLe/OpenKnowledge">OpenKnowledge</a></h4>
      <p>本地文档知识库与 RAG 问答助手，打通文档解析、Embedding、pgvector 检索与对话链路。</p>
      <p><code>Next.js</code> <code>FastAPI</code> <code>pgvector</code></p>
    </td>
  </tr>
</table>
