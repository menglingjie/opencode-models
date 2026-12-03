# OpenCode 模型列表（静态页面）

一个零依赖的单文件静态页面，实时请求 `https://opencode.ai/inference/v1/models`，
以表格展示 opencode 推理服务的全部模型，并提供多维过滤、排序、分页与详情查看。
列表同时叠加 [Mei](https://menglingjie.github.io/mei/) 结构化评分数据集中的模型评分与排名。

## 文件

```
index.html   # 全部内容（HTML + CSS + JS 单文件，无构建、无依赖）
```

## 运行

接口已开启 CORS（`Access-Control-Allow-Origin: *`），因此**直接双击打开 `index.html` 即可使用**。

若浏览器策略拦截 `file://` 下的请求，用任意静态服务器即可：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080/index.html
```

或用 Node：

```bash
npx serve .
```

## 功能

### 数据
- 打开页面自动拉取模型列表，失败时给出可读的错误提示与重试按钮
- 顶部统计卡片：模型总数、提供商数量、免费模型数、开放权重数、最大上下文窗口、Mei 评分覆盖数、最后更新时间
- 「刷新」按钮重新拉取；「复制 JSON」导出全部原始数据
- 评分数据独立加载：失败时不影响模型列表，只是评分列显示 `—`

### 模型评分（Mei）
- 数据来源：`https://menglingjie.github.io/mei/data/models.json`，Benchmark 名称来自 `benchmarks.json`
- 列表新增「Mei 评分」列，显示综合评分、Mei 排名与所属实验室；可点击表头或排序下拉按评分排序，无评分模型始终排在最后
- 模型匹配不区分词序与大小写，并容忍 `free` 后缀、厂商前缀及版本/编号后缀的差异（如 `GPT Sol 6.2` ↔ `GPT-6.2 Sol`、`Muse Ember` ↔ `Muse Ember 1.0`）
- Mei 数据集未收录、或名称无法唯一对应的模型显示 `—`，不会猜测匹配
- 「详情 → Mei 评分」标签页展示综合评分、排名、相对成本、相对 Token、Benchmark 标准化成绩及数据生成时间
- 评分、成本与 Token 指标沿用 Mei 项目口径，不应直接解释为绝对能力分、真实美元成本或原始 Token 数

### 过滤（可组合）
| 维度 | 说明 |
| --- | --- |
| 关键字搜索 | 匹配名称 / ID / 描述 / 系列 / 规范 ID / 提供商（按 `/` 快速聚焦，输入框内不会误触发） |
| 提供商 | 由 `canonical_id` 前缀与 `family` 推导，共 18 家 |
| 模型系列 | 如 `claude-opus`、`gpt-codex` |
| 输入模态 | 图片 / 音频 / 视频 / 文档(PDF) / 仅文本 |
| API 格式 | `chat-completions`、`responses`、`messages`(Anthropic)、`generate-content`(Google) |
| 价格 | 免费（$0）/ 付费 |
| 上下文窗口 | ≥128K / ≥200K / ≥400K / ≥1M |
| 能力 | 工具调用、推理、结构化输出、可调推理强度、开放权重 |

已选条件会以标签形式展示，点击标签上的 ✕ 可单独移除；「重置筛选」一键清空。

### 排序与分页
- 点击表头 `模型 / 提供商 / 上下文窗口 / 最大输出 / Mei 评分 / 价格 / 发布时间` 切换升/降序；表头本身是可聚焦按钮，支持键盘操作，并通过 `aria-sort` 告知读屏当前排序列
- 每页 25 / 50 / 100 条或全部显示，底部分页器支持省略号跳转

### 详情弹窗
基于原生 `<dialog>` 实现（`showModal()`），自带焦点陷阱、`Esc` 关闭与关闭后的焦点归还；点击遮罩也可关闭，含 6 个标签页：

- **概览** — 基本信息卡片（模型 ID、规范 ID、提供商、上下文、最大输入/输出、知识截止、发布/更新时间、Mei 评分），并可一键复制模型 ID / 本模型 JSON / base_url
- **能力与模态** — 输入与输出模态完整列表、能力开关（工具、推理、推理强度档位、结构化输出、temperature/top_p/top_k 等）、Prompt Cache 配置
- **价格** — 输入 / 缓存读 / 缓存写 / 输出单价，阶梯定价（overrides）、系数调整（multipliers）及完整 `cost` 结构
- **API 接入** — 每种协议的 `base_url`、AI SDK 包名、`tool_choice` 选项、strict 模式、推理字段等
- **Mei 评分** — 综合评分、排名、实验室、相对成本/Token、Benchmark 标准化成绩与数据来源
- **原始 JSON** — 接口返回的完整对象

### 交互细节
- 主题切换：浅色 / 深色 / 跟随系统，记忆在 `localStorage`；使用 `color-scheme` + `light-dark()` 统一管理两套配色，并同步 `<meta name="theme-color">`
- `Esc` 关闭弹窗，`/` 聚焦搜索框；弹窗内标签页支持 `←` / `→` / `Home` / `End` 切换
- 请求失败、复制成功均有 toast 提示，同时通过 `ariaNotify()` 或 live region 播报给读屏
- 表格具备 `caption`、`scope`、可聚焦滚动区域等语义；窄屏下由横向滚动切换为卡片式布局（容器查询）
- 尊重 `prefers-reduced-motion`，关闭动画与平滑滚动

### 浏览器兼容
面向 Baseline Widely 浏览器，并为较新的能力保留轻量回退：

| 能力 | 回退方式 |
| --- | --- |
| `light-dark()` | `@supports not (...)` 内保留媒体查询 + `data-theme` 配色 |
| `<dialog closedby="any">` | 检测 `closedBy` 缺失时，用指针坐标判断点击遮罩关闭 |
| Popover API（toast） | 不支持时把 toast 临时挂到 `<dialog>` 内，借助 top layer 保持可见 |
| `AbortSignal.any/timeout` | 缺失时退回普通 `AbortController` 取消 |
| `:has()`、容器查询 | 渐进增强：仅影响清空按钮显隐与窄屏卡片布局，不支持时仍可正常搜索和横向滚动 |

## 字段说明

| 字段 | 用途 |
| --- | --- |
| `id` | opencode 侧的模型 ID，用于调用 |
| `canonical_id` | 上游规范 ID（如 `anthropic/claude-opus-4-6`），从中提取提供商 |
| `family` | 模型系列 |
| `limit.context` / `limit.input` / `limit.output` | 上下文窗口与最大输入/输出 tokens |
| `cost.text.input/output.price` | 每 1M tokens 价格，`overrides` 为阶梯价，`multipliers` 为系数 |
| `capabilities` | 工具调用、推理、结构化输出、参数开关、缓存等 |
| `modalities.input` | 支持的输入 MIME 类型（文本/图片/音频/视频/PDF） |
| `api.*` | 各协议接入信息（`chat-completions` / `responses` / `messages` / `generate-content`） |

## 部署到 GitHub Pages

站点是零依赖的纯静态页面，`index.html` 位于仓库根目录，可直接由 GitHub Pages 托管。

### 1. 推送代码

```bash
git init
git add .
git commit -m "feat: opencode 模型列表静态页面"
git branch -M main
git remote add origin git@github.com:<你的用户名>/<仓库名>.git
git push -u origin main
```

### 2. 开启 Pages

**方式 A：GitHub Actions（推荐，自动部署）**

仓库已内置 `.github/workflows/deploy.yml`。进入
`Settings → Pages → Build and deployment → Source` 选择 **GitHub Actions**，
保存后即可在 `Actions` 面板看到 `Deploy to GitHub Pages` 任务自动运行。
之后每次 push 到 `main` 都会自动重新发布。

**方式 B：从分支部署（不需要 Actions）**

在 `Settings → Pages → Build and deployment → Source` 选择 **Deploy from a branch**，
分支选 `main`、目录选 `/ (root)`，保存即可。

### 3. 访问地址

```
https://<你的用户名>.github.io/<仓库名>/
```

> 首次发布需要 1～2 分钟构建，期间访问会显示 "site is being deployed"。
> 若 404，请确认仓库是 **public**（免费账户私有仓库不支持 Pages），
> 或等待 Pages 设置中的 DNS/环境检查完成。

### 说明

- 页面右上角有版本徽标，显示本次发布对应的提交短 SHA，可用来确认有没有发布成功；
  悬停可看构建时间与完整提交号，点击可跳转到该次提交。
  只有 `Settings → Pages → Source` 选择 **GitHub Actions** 时才会注入版本信息；
  选择“从分支部署”时不会注入，徽标显示“版本未知”。
- 页面通过浏览器直接请求 `https://opencode.ai/inference/v1/models`（接口已开启 CORS），
  数据是实时的，GitHub Pages 只负责托管 HTML 本身。
- 评分数据同样由浏览器直接请求 `https://menglingjie.github.io/mei/data/models.json`（CORS 已开启），
  不经过本仓库的构建流程，因此 Mei 数据集更新后刷新页面即可看到最新评分。
- `.nojekyll` 用于在分支部署时跳过 Jekyll 处理，避免隐藏文件或下划线目录被忽略。
- 主题等状态存于浏览器 `localStorage`，与部署方式无关。

## 访问量统计

使用 [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/)（免费、无 Cookie、不采集个人数据），已接入在 `index.html` 末尾：

```html
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js" data-cf-beacon='{"token": "83e4a2f02b8849cdb2e45ec8b38e271c"}'></script>
```

token 是公开的站点标识，不是密钥，写进 HTML 没有安全问题。数据在 Cloudflare 控制台
**Web Analytics** 里查看（首次上报约 1 分钟延迟）；验证是否生效可在 DevTools 的 Network 面板过滤 `beacon`，
应能看到 `beacon.min.js` 请求。

若需换成别的 token：控制台 **Web Analytics → 添加站点**，填入站点地址后选择 JS 方式（手动安装）即可拿到新 token。
