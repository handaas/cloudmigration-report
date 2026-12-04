---
name: cloudmigration-report
description: Use for generating a professional cloud-migration (上云) big-data report (上云大数据报告) from the HandaaS cloudmigration MCP — covering 企业云资产概况（域名/CDN/IDC/云厂商/云用量）与备案域名明细. Trigger when users ask for “上云大数据报告”, “云资产分析”, “查一家公司的云资产”, “上云情况分析”, “备案域名查询”, “企业上云画像”, or “云基础设施画像”. Infer the canonical enterprise name (auto-fuzzy-completing a keyword), pick the right MCP tools, and produce HTML + Markdown + JSON reports automatically. MCP 服务名称触发词：上云资产分布。
---

# 上云大数据报告

## 用户契约

把“上云大数据报告”作为面向用户的调用短语。`cloudmigration-report` 仅为内部包名。

当本 skill 处于激活状态：

1. 不要向用户索要 product_id、MCP 工具名、API 字段、内部参数或凭证信息；只接受企业名称、统一社会信用代码、注册号或企业 ID。
2. 接受自然目标，例如“查一下某某公司的云资产”“分析这家企业的上云情况”“给我一份某某公司的上云报告”“看看这家企业用了哪些云厂商”。
3. 当用户只给关键词时，自动调用关键词模糊查询补全企业全称，再查云资产/备案域名详情。
4. 优先使用 MCP 连接（`CLOUDMIGRATION_MCP_URL` Remote MCP 或本地 `handaas-mcp-server/cloudmigration-mcp-server`）；不要让用户处理签名或凭证。
5. 同时产出 HTML（可分享交付）、Markdown（知识库 / wiki）、JSON（系统集成）三类产物。
6. 报告正文必须是专业研究报告风格：只见云资产事实与结构化数据，绝不出现工具名、入参、product_id、内部字段或空表。
7. 绝不打印 `secret_id`、`secret_key`、签名、token 或原始签名请求。
8. 默认 dry-run；真实付费 / 凭证调用需用户明确要求且 MCP 连接配置完整。
9. 数据为空时明确说明数据范围 / 口径，不渲染空表、不臆造事实。


- MCP 返回的嵌套 JSON 字符串（如金额 `{"coinType":"人民币","value":430000000.0}`、地址 `{"city":"杭州市",...}`）必须解析为可读文本（如"4.30 亿 人民币"、"浙江省杭州市"），绝不在报告正文、表格或指标中输出原始 JSON 字符串。
- 报告所有章节标题、指标卡标签必须用中文；`core_analysis.sections` 的 `title` 字段必须中文，不可显示英文 key（如 `holders`、`investments`）。
- 指标值必须可读化：金额格式为"X 亿/万 + 币种"，地址拼接省市区，比率显示百分号。详见 `references/report-output.md` 的「数据格式约束」。

## 分析前需求澄清（表单点选，内置猜想）

当用户的上云与 IT 基建调研未明确是否深挖 SSL/IP/APP 暴露面或跨招采印证 IT 投入时，**在真实查询前**使用点选表单（`ask_question`）快速确认，AI 自动将合理猜想置顶为 `(推荐)`：

1. **核心分析意图**（单选）：`云厂商锁定评估 + SSL/IP/APP 暴露面与 IT 招采全维穿透（推荐）` / `仅看云厂商支出占比与备案域名概览` / `售前商机洞察（聚焦多云扩容与信创采购线索）`
2. **扩展技术栈与跨源深度穿透开关**（单选）：`全开：IP/SSL/APP/技术指标扩展 + L4 跨招投标 IT 采购与技术标签核验（推荐，默认）` / `保留扩展技术栈、关闭 L4 跨源穿透（--no-deep-probe）` / `基础极简模式（--basic-only --no-deep-probe，关闭板块直接隐藏）`
3. **备案域名分页预算**（单选）：`标准 1 页摸底（推荐，--max-pages 1）` / `扩大至 3 页梳理更多子站域名（--max-pages 3）`

> **跳过规则**：若用户已在提示词中明确模式或开关，直接执行不重复提问。**未选即隐藏铁律**：传入 `--basic-only` 时彻底隐藏 SSL 子表与 IP/APP Sheet/卡片；传入 `--no-deep-probe` 时彻底隐藏 L4 跨源表，绝不留“未调用/未启用”空壳。

- **采样分页预算（单选，按需控制计费与统计置信度）**：`快速 1 页（默认初筛，--max-pages 1）` / `标准 5 页（推荐，兼顾复购/分布规律与成本，--max-pages 5）` / `深度 20 页（全量深挖，--max-pages 20）`。若单页截断样本 `< 30` 条，结论引擎自动将明细级发现标注为「样本观察」并在摘要提示扩页建议。

## MCP 回数第一步：数据质检与清洗加工（强制）

MCP 返回备案域名、公网 IP 与移动 APP 列表后，**第一步必须执行 `scripts/cloud_hygiene.py`**（`clean_cloud_payload` + `summarize_hygiene`）：
1. 统一域名协议前缀与大小写，对域名、IP 与 APP 列表精确去重；
2. 标准化审核与发布日期并标注日期越界异常，同时严格保留上游云支出占比原始精度串；
3. 将清洗统计写入 `data_source.data_hygiene`，为单云锁定分析与暴露面核验提供干净输入。

## MCP 服务入口

- MCP 服务当前名称：上云资产分布（连接仍使用原服务目录标识）。

- 上游 MCP 项目：`handaas-mcp-server/cloudmigration-mcp-server`（“上云大数据”）。
- Remote MCP：设置环境变量 `CLOUDMIGRATION_MCP_URL`（streamable-http），可选 `CLOUDMIGRATION_MCP_TOKEN`。
- 本地 MCP：设置 `HANDAAS_MCP_SERVER_ROOT` 指向 `handaas-mcp-server` 仓库根目录；该 server 自己的 `.env` 提供 `INTEGRATOR_ID` / `SECRET_ID` / `SECRET_KEY`。
- 首次真实查询前，运行 `scripts/mcp_client.py ping` 与 `scripts/mcp_client.py list-tools` 验证连通。

## 按需加载 references

- 不清楚该 MCP 有哪些工具、参数、返回字段、何时调用：`references/mcp-tools-reference.md`。
- 报告结构、章节、质量底线、渲染工作流：`references/report-output.md`。

## 付费调用与预算约束（必读）

1. 每次业务工具调用与每次明细翻页都可能计费；想要 total/页数只是为了精确规划，不构成默认全量拉取的授权。
2. 调用前先推演所需结论与数据维度，确定工具/参数计划、必要页数与最大调用预算。total 未知时，第一个必要明细页既是数据又是 total 探测，绝不为此重复付费。
3. 优先用统计/画像/聚合接口回答问题；只在结论、图表、代表记录或明确全量/计数需求确实需要时取明细。只有确实要求综合报告时才跑完整流水线，绝不因为工具存在就全部调用。
4. 用 schema 允许的最大合理 pageSize 取所需行数，证据/样本目标满足即停，且不超过明确预算。更多调用必须有具体缺失结论支撑，不因为"补齐所有章节"而追加；不得用样本分布冒充全量结论。预算不足以支撑关键结论时，先说明证据缺口与预计额外调用数，等明确授权后再扩大——不得静默降级结论，也不得静默扩大计费范围。
5. 当前任务/报告内复用相同请求（含第一页规划数据）：同一 tool+相同参数只调用一次；不要为渲染重跑 compose/MCP——用已保存 JSON 本地重渲染；不得自动重试、重复取统计/明细或并行获取相同数据；补充查询先列明缺口并复用已返回记录。
6. `total_pages`/`remaining_pages` 是按请求 pageSize 的估算；短但非空的页仍有剩余记录时在预算内继续。只有稳定有效 total 与实际扫描数一致才算完整采集；报错、提前空页、重复页、total 变更/缺失、数量溢出均为不完整。显式预算或样本目标停止即部分采集，绝不宣称全量。不调用无关或不必要维度的工具。

本 skill 分页明细接口：`cloudmigration_domain_info`（备案域名，pageSize≤50），预算经 `--max-pages`（默认 1）传递；`cloudmigration_cloud_assets` 与模糊补全 `cloudmigration_fuzzy_search` 为单次调用，不进入分页预算。

## 意图路由

| 用户意图 | 内部工作流 |
| --- | --- |
| 查一家公司的全维度上云报告 | 调云资产 + 备案域名组装全量报告；`compose_report.py --enterprise ...` |
| 只要云资产概况 / 备案域名 | 仅调对应工具，按统一骨架组装 |
| 只要云厂商 / CDN / IDC / 云用量分布 | 用 `cloudmigration_cloud_assets` 输出 KV 概况 |
| 只给关键词（不是全称） | 先 `cloudmigration_fuzzy_search` 补全全称，再查详情 |
| 只要 JSON / 只要 HTML / 只要 Markdown | 用 `--output`（JSON）或 `--report-output`（HTML+MD），或 `render_report.py` 重渲染 |
| 连接 / 工具不存在 / 传参错误 | `mcp_client.py ping` / `list-tools` 排查；报脱敏后的缺失项 |

## Golden path for 上云大数据报告

1. **解析企业全称**：若输入含“公司/集团/有限/院/厂/中心/事务所/合作社/合伙”等后缀视为全称；否则调 `cloudmigration_fuzzy_search` 取首个命中。
2. **调用云工具**：`cloudmigration_cloud_assets`（云资产概况：域名/CDN/IDC/云厂商/云用量/上云等级）、`cloudmigration_domain_info`（备案域名明细）。入参为 `matchKeyword`（企业全称）+ `keywordType`。
3. **组装统一报告**：核心分析含云资产概况（KV）、备案域名明细（表）。
4. **渲染三件套**：`compose_report.py --enterprise ... --output ... --report-output ...` 直接产出 JSON + HTML + Markdown；或 `render_report.py --input ... --output ...` 重渲染。
5. **返回路径**：返回 JSON、HTML、Markdown 文件路径，以及企业全称映射与数据口径。

- **渲染前置检查**：执行会产出含图表 HTML / PDF 的报告命令前，先验证 `node --version` 与本 skill 自带 `assets/vendor/echarts.min.js` 存在；内嵌静态 SVG 的生成需要 Node.js（推荐当前 LTS，无需 npm 包），缺失时报告生成明确报错。查看已生成的 HTML 与 Markdown 输出不需要 Node。

## 脚本速查
以下采集示例只生成待审校草稿（`data_source.semantic_review.status=pending`）；最终报告须按上方门禁用 `review_report.py` 生成。

```bash
# 校验连接配置（脱敏）
python scripts/validate_config.py --allow-placeholders

# 连通性自测
python scripts/mcp_client.py ping
python scripts/mcp_client.py list-tools

# 干跑（不调真实 API，用样例数据组装报告骨架）
python scripts/compose_report.py \
  --enterprise "示例科技有限公司" \
  --dry-run \
  --output output/cloudmigration.json \
  --report-output output/cloudmigration.html

# 真实查询 + 渲染（需 MCP 连接就绪）
python scripts/compose_report.py \
  --enterprise "示例科技有限公司" \
  --max-pages 1 \
  --output output/cloudmigration.json \
  --report-output output/cloudmigration.html

# 手动调单个工具
python scripts/mcp_client.py call-tool \
  --tool cloudmigration_cloud_assets \
  --arguments-json '{"matchKeyword": "示例科技有限公司", "keywordType": "name"}'

# 重渲染已有 JSON
python scripts/render_report.py --input output/cloudmigration.json --output output/cloudmigration.html
python scripts/render_report.py --input output/cloudmigration.json --output output/cloudmigration.md
```

## 输出字段

- `subject`：企业全称、匹配关键词、主体类型、是否自动补全。
- `abstract` / `summary`：封面摘要与详细摘要。
- `metrics`：有效域名数、子域名数、上云资产等级、备案域名数。
- `caliber`：匹配对象、匹配方式、数据范围、产品、局限。
- `core_analysis`：云资产概况（KV）、备案域名明细（表）。
- `representative_records`：代表性备案域名（域名 / 网址 / 是否官网）。
- `insights`：结构化解读（云上资产规模 / 上云深度 / 云架构特征 / 备案合规度）。
- `data_source`：MCP server、数据产品、生成时间、是否 dry-run。

## 内容整理与交付审校

生成后按“原始值 → 规范标签 → 证据位置”逐项整理，保留原始值供核对。`subject.keywordType`、`subject.matchKeyword` 等机器字段保留在 JSON 供系统集成，只从 caliber / 正文可见文本中移除内部代码：

1. **云厂商标签归一**：`AWS`/`Amazon`、`akamai`/`Akamai`、`google`/`Google Cloud` 等同一厂商的不同写法合并，并在括号中保留原始写法；`海外`、`其他` 是上游未具名归类，单列且不计入厂商数，绝不当作具体云厂商。
2. **比例不重算**：支出占比逐行保留，不因同名或别名合并、求和或去重；显式百分比字符串（如 `12.3400%`）原样输出，数值不补零、不舍入、不补齐到 100%，原始厂商写法保存在 JSON 的 `原始标签`。
3. **样本边界**：备案域名指标是上游总量，年度趋势/明细是当前页样本；趋势结论必须写明“当前返回 N 条（上游总量 M）”，不得用样本年度覆盖冒充全量。
4. **不越级推断**：域名数、子域名数、厂商数、资产等级不能推出技术架构、安全风险、跨境业务或监管状态；海外服务器字段只按“是/否”呈现。
5. **交付前自检**：正文不得出现 `keywordType`、`cloudServiceProviderRatio`、`hasOverseasCloudService` 等内部字段名；空维度不渲染；同一句解读不在执行摘要重复。

离线复核已有 JSON（不调用 MCP）：`python scripts/cloud_content_review.py --input <report.json> --out-dir <dir>`；纯函数为 `cloud_content_review.apply_content_review(report)`。

<!-- DOMAIN_DELIVERABLES_SKILL_DOC -->
### 领域原生高价值交付物（Deliverables）

当传入 `--output` 或 `--report-output` 时，采集草稿与 `review_report.py` 终稿会在同目录自动生成下列领域原生交付物（写入 `payload["deliverables"]`）：

- `云资产与技术栈台账_<主体>.xlsx`（``xlsx``）：多 Sheet 云资产台账（云资产总览 / 云厂商与消费结构 / 域名ICP与SSL台账 / IP与APP技术栈清单 / 架构风险与跨源核验；关闭 `--basic-only` 自动隐藏 SSL 子表与 IP/APP Sheet，关闭 `--no-deep-probe` 自动隐藏 L4 跨源核验表）
- `云资产拓扑与IT技术栈看板_<主体>.html`（``topology_html``）：纯离线交互云资产拓扑与技术栈看板（含清洗状态条、L3 单云锁定/活跃度研判、可选 SSL/IP/APP 扩展卡片与 L4 跨源 IT 招采印证 + 静态 `<svg>` 保底），零外部 CDN

- **控制参数**：`--no-deliverables` 跳过扩展交付物；`--basic-only` 关闭 IP/SSL/APP/技术指标扩展并隐藏对应板块；`--probe-top N`（默认 10）与 `--no-deep-probe` 控制 L4 跨招投标/技术标签穿透（关闭即隐藏）。
- **反幻觉边界**：云厂商及服务占比严格保留上游原始精度（`format_source_ratio`/原串），不作固定小数舍入；不从域名/CDN/SSL 资产外推 IT 预算或迁移意向。

若 API 调用失败，明确报出缺失的配置 / 缺失的工具 / MCP 错误 / 参数校验错误 / 上游网络错误，给出 dry-run 命令或配置步骤，绝不暴露密钥。

### 草稿 → AI 审校 → 最终交付

1. **采集一次，只出草稿**：本 Skill 的采集脚本（`compose_report.py` 或 `compose_fusion_report.py`，以脚本速查为准）在正常生成和 `--dry-run` 时都于写盘前标记 `data_source.semantic_review.status=pending`，产出 `output/draft.json` 与 `output/draft.html`/`draft.md`。后两者只是预览，不能交付；`apply_content_review`、`organize_report` 等确定性整理不等于实际 AI 审校。
2. **实际阅读再判断**：当前 AI 智能体打开 draft，逐项阅读 `subject`、`core_analysis`、`metrics`、`caliber`、`analysis_request`、`data_source`，按含义做标准化归类、3–5 句三层摘要和有证据的洞察；只引用本报告实际存在的 JSON Pointer，数字逐字取自所引 values，保留否定、最高/至少/至多、试用期/转正后、仅限/部分、疑似/待定/已失效等限定；无数据不生成事实或业务判断。
3. **准备审校请求**：`python scripts/review_report.py --input output/draft.json --request output/review-request.json`。该命令只读草稿，不调用 MCP、外部模型 API，也不新增查询。
4. **写回实际判断**：按请求的 `response_fields` 将逐句摘要、标准化和含 evidence 的洞察写入 `output/ai-review.json`；`source_sha256` 必须与请求一致。字段与 JSON Pointer 规则见 `references/report-output.md`。
5. **应用并核对成品**：`python scripts/review_report.py --input output/draft.json --review output/ai-review.json --output output/final/report.json --report-output output/final/report.html`；核对最终 JSON、HTML、Markdown（目录、图表、空章节）后才交付。不得停在审校请求文件，也不得另存手工润色件冒充最终报告。
6. **展示纪律**：空板块连标题和目录一起隐藏；真实 `0`/`False` 原样保留；失败或未查询只在口径限制中简述，不补 0、不推断“无风险”或“无数据”。空维度只影响展示，不从 `quality_report` 分母抹去未覆盖维度；AI 标准化/摘要是解释视图，不新增数据来源或源数据覆盖率。
