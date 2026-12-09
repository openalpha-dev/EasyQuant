# EasyQuant

**中文** · [English](README.en.md)

[C 端产品 · 个人用户](https://trade.goeasyquant.com) · [官网](https://www.goeasyquant.com) · [B 端控制台](https://console.goeasyquant.com) · [AI 投研](https://www.goeasyquant.com/ai.html) · [AlphaSpec 开源](https://github.com/openalpha-dev/alphaspec) · [EasyQuant Research 开源](https://github.com/openalpha-dev/easyquant-research)

EasyQuant 是一个面向 **C 端量化体验** 与 **B 端运营管理** 的多租户量化交易平台，同时提供 **AI 投研接入层**——研究引擎 MCP 与 AlphaSpec 可审计策略契约，让大模型和研究 agent 产出的想法经过同一道门禁，接入同一套执行底座。

它以 C 端用户视角把“选策略 → 看信号 → 做回测 → 模拟跟踪 → 复盘优化”串成一条完整体验；同时在同一套内核上提供 B 端运营控制台，用于管理租户、策略、行情、风控、执行、任务与审计。适合希望**自建量化产品 / 量化 SaaS 底座 / 策略研究与执行工程**的团队关注与交流。

> **当前状态：项目介绍先行，代码暂未公开。**  
> 本仓库先发布产品定位、系统架构与模块规划，用于项目展示与技术交流；代码与部署文档将按模块整理后分阶段发布。  
> 以下能力描述基于当前系统设计与已实现原型，部分券商/行情适配仍在持续验证中，不代表所有能力已开箱可用。

## 你可以用它做什么（C 端视角）

- **策略发现与使用**：基于策略模板/DSL 配置策略参数，查看策略说明与运行状态。
- **回测验证**：对策略做历史回测，查看收益曲线、回撤、交易明细与报告结果。
- **模拟交易跟踪**：在纸面交易环境观察信号触发、委托与持仓变化，低成本验证思路。
- **信号与市场观察**：围绕标的池/行情数据查看机会与风险信号（能力随模块启用情况而异）。
- **AI 辅助理解**：通过内置帮助/知识库能力降低策略与平台使用门槛（可选启用）。

## 平台能力（B 端 / 运营视角）

- **多租户与账号体系**：租户隔离、用户/权限、配额与套餐治理。
- **策略治理**：策略实例、DSL 草稿/版本/发布激活、模板与参数管理。
- **行情与数据管理**：多行情源接入、Tick/1m K 线入库、数据质量巡检与补数任务。
- **执行与风控**：模拟执行、实盘网关骨架（CTP/QMT/XTP/TORA/OpenCTP 等）、风控预检链、风控事件与审计。
- **运维与可观测性**：任务调度、告警中心、运行指标、Prometheus/Grafana 监控。

## AI 投研：研究引擎 MCP 与 AlphaSpec 契约

模型、因子与大模型 agent 负责提出想法；从信号到真实成交之间的仓位、调仓、风控、执行、账本与对账，由同一套系统负责。研究框架不用换，把结果交过来就行。

### EasyQuant Research：研究引擎开放客户端

通过 MCP、Agent Skill 或命令行，在任意 agent 里跑条件选股、组合回测、择时回测与因子体检，结果可写成 AlphaSpec 草稿，再交给平台门禁。

- **四种能力**：条件选股、组合回测、择时回测、因子体检，覆盖 A 股、场内 ETF、美股、港股与期货。
- **三种接入**：MCP Server、Agent Skill、CLI / Python，适配 Claude Code、Cursor、Codex、WorkBuddy 等 agent。
- **研究只读**：没有下单或账户类工具；研究结果只写成策略草稿，不会创建或启动策略。
- **可复现**：每个结果都带 `spec_hash`（规格哈希）、`data_asof`（数据截至日）与 `caveats`（口径与偏差提示）。

```bash
pip install "easyquant-research[mcp]"

easyquant-research fields --market cn_stock --search roe   # 离线查字段，不扣额度
easyquant-research screen --condition "(roe_yearly > 15) * (close > MA(close, 60))"
easyquant-research-mcp                                     # 以 MCP 方式接入 agent
```

仓库：[openalpha-dev/easyquant-research](https://github.com/openalpha-dev/easyquant-research)（Apache-2.0）

### AlphaSpec：AI 与实盘之间的可审计契约

策略不是一段代码，而是一份声明式 JSON 文档：用哪些指标、什么条件进出场、止损与仓位怎么设、在哪个市场交易。规范、校验器、指标目录与示例以 Apache-2.0 开源。

- **当场校验**：提交之前就知道结构对不对，不用先跑一遍才发现。
- **天然适合大模型**：按 JSON Schema 约束输出，生成的文档结构一定合法。
- **可以逐项对比**：两版策略差在哪个参数一目了然，迭代有据可依。
- **审一份文档，而不是审一段代码**：文档里没有可执行代码，也就没有注入面。
- **编译期拦住前视**：跨周期指标使用未收盘数据，提交时直接拒收。

四份契约各有 JSON Schema：策略文档（artifact）、每日分数（score）、门禁结果（gate-result）、执行证据（evidence）。

```bash
pip install alphaspec

alphaspec validate strategy.json           # 离线校验
alphaspec submit strategy.json --evaluate  # 提交并请求平台评估
alphaspec evidence --artifact 42           # 查看运行后真实发生了什么
```

仓库：[openalpha-dev/alphaspec](https://github.com/openalpha-dev/alphaspec)（Apache-2.0）

### 门禁：AI 批量生成，门禁就要更严

AI 一次能产出成百上千个候选，搜索本身就会制造好看的回测。所以门禁不接受提交方自报的数字，一律由平台按同一套口径复算。

- **平台指定评估窗口**：样本内与最近一段样本外，提交方不能挑区间。
- **样本外校验**：样本外表现不能明显弱于样本内。
- **多重比较校正**：按声明的尝试次数做 Deflated Sharpe 校正，试得越多，门槛越高。
- **真实可成交口径**：T+1、涨跌停、整手、最低佣金都按真实规则计算。
- **通过也只进模拟**：转为模拟策略后默认停用，启动由人确认。

门禁通过率可能很低，这正是它可信的原因。无论信号来自研究员、规则还是 AI，都走同一条路、过同一道闸。

### 权限分层

| 能力 | agent | 说明 |
|---|---|---|
| 读取行情、因子、指标目录 | 开放 | 与登录用户同一套数据权限 |
| 提交策略文档、上传每日分数 | 开放 | 提交前按 JSON Schema 与规则校验，不合法当场拒收 |
| 回测与门禁评估 | 平台复算 | 评估窗口由平台指定，不接受自报数字，按日配额 |
| 读取执行证据 | 开放 | 按时运行、拒单原因与建议、目标偏差、滑点、逐笔台账 |
| 转为模拟策略 | 须过门禁 | 只有平台评估通过的策略才能转，创建后默认停用 |
| 启动或停止策略 | 不开放 | 由人在控制台确认 |
| 直接下单、修改账户级风控 | 永不开放 | 订单只能由运行中的策略产生，并经过同一套风控预检 |

## 全景架构

下图展示了平台从入口到数据底座的整体分层：C 端门户、B 端控制台、小程序/Agent 等入口共享同一套研究—交易—记账内核。

![EasyQuant 平台全景架构](images/fig3-architecture.svg)

## 从研究到执行的闭环

EasyQuant 关注的不只是“出信号”，而是把信号之后的验证、执行、记账与复盘串起来。

![EasyQuant 研究到执行闭环](images/fig4-closed-loop.svg)

典型数据流：

```text
行情源/Tick -> 入库与聚合(1m Bar) -> 策略评估(DSL/模板)
      -> 风控预检 -> 模拟/实盘执行 -> 订单/成交/持仓/资金记录 -> 监控告警/复盘
```

## 工程深度（信号之下）

量化系统真正难的部分往往在信号之外：数据质量、执行链路、风控约束、账本一致性与可观测性。

![EasyQuant 信号之下的工程能力](images/fig2-below-waterline.svg)

## 支持的市场

C 端把市场分成 4 个分组，切换分组会同时切换账户、菜单、可建策略与股票池的范围。A 股组恒开放，其余三组由运营开关控制。

| 分组 | 包含市场 | 交收 | 方向 | 每手 | 涨跌停 | 账户 | 数据 |
|---|---|---|---|---|---|---|---|
| A 股 | `cn_stock` `cn_etf` `cn_convbond` | 股票、ETF T+1；可转债 T+0 | 只做多 | 100 股 / 100 份 / 10 张 | 10% / 20% / 30%，封板不成交 | 人民币现金，全额买入 | 日线 + 60/30/15/5 分钟；前复权 / 后复权 / 不复权 |
| 美股 | `us_equity` | T+0 可日内回转 | 只做多（做空未开放） | 1 股 | 无 | 美元账户，组合按汇率折人民币 | 日线（分钟线未开放）；默认标普 500 基准 |
| 港股 | `hk_stock` | T+0 | 只做多 | 逐只按主数据（100 / 200 / 4000 股…） | 按交易所规则 | 港币账户 | 日线；默认恒生指数基准 |
| 期货 | `cn_future` | T+0，日内可多次开平 | 双向：开多 / 平多 / 开空 / 平空 | 1 手起，按合约乘数计盈亏 | 按合约 | 人民币保证金账户，逐日盯市 | 日线（主力连续，换月复权）；近 90 个品种、5 年 |

> 交收、每手、最小变动价位、佣金、印花税与滑点都读执行规则与成本配置，回测、模拟成交与预演用的是同一份值，可按账户调整。能力项按引擎**实际打通**的写，不按开关位写——所以美股做空、美股与港股分钟线都标为未开放。

### 研究引擎（MCP）的市场支持与限制

MCP 的选股、回测与因子体检覆盖 A 股、ETF、美股、港股、期货，各市场的可用字段与流动性门槛不同：

| 市场 | 可用字段 | 点时流动性门槛 | 备注 |
|---|---|---|---|
| A 股 | 价量 + 估值、财务、全局因子 | 不设 | 唯一支持因子策略、动态股票池与形态识别的市场 |
| ETF | 价量 + 份额 / 规模 + 沪深 300 / 上证指数 | 不设 | 全局因子仅 `ETF_MOM_RA` 可用 |
| 美股 | 仅价量 | 20 日均成交额 ≥ 1000 万美元，且不复权价 ≥ 5 美元 | 分钟线未开放 |
| 港股 | 仅价量 | 20 日均成交额 ≥ 1000 万港元，且不复权价 ≥ 1 港元 | 日线 |
| 期货 | 仅价量 | 20 日均成交额 ≥ 10 亿元 | 品种主力连续 |

> 在只有价量的市场写 A 股字段（如 `roe`），条件会恒不成立却不报错，所以 MCP 与画布在入口就拦截并提示。流动性门槛按每个调仓日**当时**的 20 日均成交额与不复权价判断，不使用未来数据。

### 平台建模的其他市场

场内期权（`cn_option`）与加密货币现货（`crypto_spot`）已在平台内建模——合约乘数、保证金、7×24 会话等规则均已具备，C 端市场选择暂未开放。

## 功能模块

| 模块 | 说明 |
|---|---|
| 行情接入 | AllTick / Infoway / Sina / Tushare / Coinbase / SimNow 等接入骨架（可用性取决于配置与凭据） |
| 行情存储 | TimescaleDB 存储 Tick 与 1m Bar，支持聚合与回补任务 |
| 策略引擎 | DSL（`params / indicators / entry / exit`）+ Ta4j 评估，支持策略版本发布/激活 |
| 事件驱动执行 | 以 1m Bar 闭合事件驱动策略评估，支持纸面执行与实盘骨架路径 |
| 回测 | 异步回测任务、结果记录与报告查询 |
| 风控 | 可插拔风控规则与预检链，覆盖下单前约束与审计记录 |
| 账户与资金 | 资金账户、流水、持仓、净值/快照等账本能力 |
| 因子服务 | Python 因子服务（FastAPI）用于因子计算/研究扩展 |
| 执行网关 | Python 执行网关（FastAPI）对接 CTP/QMT/XTP/TORA/OpenCTP 等（可选） |
| AI 帮助 | 基于 Spring AI + pgvector 的 RAG 帮助能力（可选） |
| 研究引擎 MCP | 条件选股、组合/择时回测、因子体检，MCP / Agent Skill / CLI 三种接入，只读 |
| 策略契约 | AlphaSpec 声明式 JSON 契约、离线校验器与平台门禁评估（Apache-2.0 开源） |
| 可观测性 | Actuator / Prometheus / Grafana / 任务运行记录 |

## 核心特性

**策略与研究**

- DSL 声明式策略（`params / indicators / entry / exit`），指标由 Ta4j 求值，支持版本化发布与激活
- 因子体系：Python 因子服务、因子体检（IC、分层收益、衰减）、因子与规则组合选股
- 回测：异步任务、真实成本模型、样本内/样本外切分、参数扫描与过拟合检查
- 同一份策略定义贯穿回测、模拟与实盘，避免三套逻辑漂移

**执行**

- 以**已收盘 1m bar 闭合事件**驱动策略评估，不依赖定时轮询
- 纸面交易与实盘双模式，同一个下单收口点做柜台能力校验与风控预算预占
- 算法执行：TWAP / VWAP / POV / Iceberg / Sliced；支持 TIF、条件单与多腿组合
- 柜台网关：CTP / OpenCTP / QMT / XTP / TORA / EMT / PTrade / IBKR

**风控与账本**

- 下单前预检链、预算预占、单策略与组合熔断、集中度与自适应阈值
- 资金账户、流水、持仓、净值快照与逐日对账
- 全链路审计：每笔订单可追溯到下单原因、风控判定与执行结果

**数据**

- 多行情源接入，Tick 落库并按交易时段聚合为 1m bar
- 数据质量巡检、缺口补数、复权因子、停牌与涨跌停判定
- TimescaleDB 分区与压缩，日线查询按 `trade_date` 裁剪分区

**平台与运维**

- 多租户隔离、RBAC、套餐配额
- 任务调度支持四种集群执行语义（单例 / 主节点 / 每节点 / 分片），配分布式锁与特性开关
- 告警中心、Prometheus / Grafana 指标、任务运行记录

**AI 投研**

- 研究引擎 MCP：条件选股、组合/择时回测、因子体检，研究只读
- AlphaSpec 契约、离线校验器与平台门禁复算
- 权限分层：研究开放、提交须过门禁、下单永不开放

## 技术栈

- **后端**：Java 21、Spring Boot 3.4.x、MyBatis-Plus、Flyway、Redis、TimescaleDB/PostgreSQL
- **B 端前端**：Vue 3、TypeScript、Vite、Element Plus、ECharts
- **C 端前端**：Vue 3、TypeScript、Vite、Tailwind CSS、ECharts
- **小程序**：Uni-app（微信小程序构建）
- **Python 服务**：FastAPI（因子服务 / 执行网关）
- **AI 与契约**：Spring AI + pgvector（RAG）、MCP（远程研究工具服务）、AlphaSpec JSON Schema（策略契约）
- **基础设施**：Docker Compose、Prometheus、Grafana、pgAdmin

## 模块规划

> 以下为系统模块规划（代码将按模块整理后逐步发布）。

```text
.
├── backend/
│   ├── easyquant-backend/          # Java 多模块后端（Maven 聚合工程）
│   │   ├── easyquant-app/          # Spring Boot 启动/装配/资源/测试
│   │   ├── easyquant-bff-admin/    # B 端 API
│   │   ├── easyquant-bff-consumer/ # C 端 API
│   │   ├── easyquant-bff-agent/    # Agent / MCP 接入 API
│   │   ├── easyquant-strategy-runtime/
│   │   ├── easyquant-execution/
│   │   ├── easyquant-market-data/
│   │   ├── easyquant-platform-core/
│   │   └── ...                     # 其余领域/平台模块
│   ├── easyquant-factor-py/        # 因子 Python 服务
│   └── easyquant-execution-py/     # 执行 Python 网关
├── frontend/
│   ├── easyquant-web/              # B 端管理控制台
│   ├── easyquant-consumer-web/     # C 端门户
│   └── easyquant-uniapp/           # 小程序
├── docs/                           # 架构、产品、运行手册、路线图等文档
├── deploy/                         # 部署相关资源
└── docker-compose.yml              # 本地/演示环境编排
```

后端规划为 Maven 多模块，模块边界与依赖方向在设计上按领域分层约束（市场数据、策略运行时、执行、风控、平台能力、BFF 等分层）。

## 快速体验

当前阶段以**项目展示与架构说明**为主，平台代码暂未公开，暂不提供可直接运行的安装包/镜像。

- **在线体验**：[C 端产品](https://trade.goeasyquant.com) · [B 端控制台](https://console.goeasyquant.com)（账号由平台开通，也可在官网预约演示）
- **直接用 AI 研究**：`pip install "easyquant-research[mcp]"`，或 `pip install alphaspec` 做离线契约校验
- **读设计与博客**：[AI 投研与 AlphaSpec](https://www.goeasyquant.com/ai.html) · [技术博客](https://www.goeasyquant.com/blog/)

计划发布时会优先提供：

- **Docker 一键演示环境**（基础服务 + 模拟数据 + C 端/B 端可浏览）
- **本地开发方式**（后端 / 前端 / Python 服务分模块启动）
- **最小可跑 Demo**（不依赖私有行情/券商凭据也可体验策略回测与模拟流程）

如需提前交流（产品方向、架构设计、合作/试用意向），可通过 GitHub Issues 留言。

## 官网与文档

- **C 端产品**：[trade.goeasyquant.com](https://trade.goeasyquant.com)（个人用户入口，选策略、回测、模拟跟踪与 AI 研究）
- **官网**：[www.goeasyquant.com](https://www.goeasyquant.com) · [English](https://www.goeasyquant.com/en/)
- **产品与能力**：[AI 投研与 AlphaSpec](https://www.goeasyquant.com/ai.html) · [平台能力](https://www.goeasyquant.com/system.html) · [生态与已适配通道](https://www.goeasyquant.com/ecosystem.html)
- **技术博客**：[www.goeasyquant.com/blog](https://www.goeasyquant.com/blog/)
- **开源仓库**：[AlphaSpec 规范、校验器与示例](https://github.com/openalpha-dev/alphaspec) · [EasyQuant Research 研究引擎客户端](https://github.com/openalpha-dev/easyquant-research)

> 代码未公开阶段，架构说明、运行手册与用户指南暂不随本仓库发布，整理后会通过官网与仓库同步。

## 适合谁

- 想做**量化交易平台/量化 SaaS** 的团队
- 想研究**策略 DSL、事件驱动执行、风控链、行情入库**的工程师
- 想把**大模型或研究 agent 的产出接进真实执行**，又需要门禁、审计与账本闭环的团队
- 想基于现成底座二开 **C 端量化产品** 的开发者
- 需要在私有环境中部署和扩展交易研究工具的团队

## 路线方向（示例）

- 更完整的多租户商业化能力（套餐、配额、计费、审计）
- 更稳定的实时行情与事件驱动链路
- 更多市场/券商适配与统一执行抽象
- 更强的回测/仿真一致性与可解释性
- AI 投研闭环：研究引擎 MCP 覆盖更多市场与工具，执行证据回传给研究 agent
- 门禁持续加固：多重比较校正、真实可成交口径与样本外检验

实际进度以官网与后续发布的仓库内容为准。

## 安全与合规说明

- 请勿提交任何密钥、Token、券商凭据、生产账号信息；使用 `.env.example` 作为模板。
- 默认密码/示例配置仅用于本地开发，请在部署前修改。
- 券商/行情源接入涉及账号权限与合规要求，请确保具备相应资质与授权。
- 本项目不构成投资建议，也不承诺任何收益。

## 免责声明

本项目仅用于技术研究、工程交流与系统搭建参考。量化交易、模拟交易与实盘交易均存在风险，历史回测不代表未来表现。因使用本项目产生的交易损失、数据错误、系统故障、合规问题或其他损失，由使用者自行承担。

## 开源计划

- [x] 公开产品介绍与官网（[goeasyquant.com](https://www.goeasyquant.com)）
- [x] 开源 AlphaSpec 策略契约（[Apache-2.0](https://github.com/openalpha-dev/alphaspec)）
- [x] 开源 EasyQuant Research 研究引擎客户端（[Apache-2.0](https://github.com/openalpha-dev/easyquant-research)）
- [ ] 公开架构说明与用户文档
- [ ] 整理可公开的演示环境与示例数据
- [ ] 分模块发布后端 / B 端 / C 端 / Python 服务代码
- [ ] 提供最小可跑的 Docker Demo

欢迎 Star / Watch 关注进度。

## License

平台代码未公开阶段，本仓库内容默认按“保留所有权利”理解；如需商用、转载或合作，请先与仓库所有者确认。

已开源的独立组件使用 Apache-2.0：[AlphaSpec](https://github.com/openalpha-dev/alphaspec)、[EasyQuant Research](https://github.com/openalpha-dev/easyquant-research)。平台代码发布时将补充明确的开源许可证。
