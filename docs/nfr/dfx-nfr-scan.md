# DFX / NFR 问题扫描报告

- 产品仓库：`Callous-0923/deliveryai-demo-tvp455`
- 扫描基线：`d20fb65b45424d895c48e47f04f50c87f8521a2c`（`feat/nfr-issue-scan-7hgv` = `main`）
- 扫描日期：2026-12-07
- 扫描模式：无 spec，nfr-dispatch L0 影子评审；`review_scope.mode = full`（全仓基线）
- 档位口径：仓库未提供 spec §8 与 `org-standards/tiers.yaml`，使用能力包示例默认值 T1/I1/O1/R1/P2/G1/S1/N1；结论需在产品声明档位后复核

## 1. 结论摘要

共识别 **38** 个问题：**5 blocker / 23 major / 10 minor**。

**验收结论：有条件通过（仅限概念演示/内部预览）；作为生产产品不通过。**

- 概念演示可继续发布：构建、lint、类型检查通过，19/19 E2E 通过，当前依赖 0 已知漏洞，built artifact 关键路由可渲染。
- 生产化/正式发布前必须先关闭 blocker：单元测试基建缺失、无 `nfr/compat-impact.yaml`、发布链路无质量门禁、无 CVE 门禁、降级路径无测试。
- major 主要集中在：E2E 覆盖缺口与脆弱定位、dev/prod 环境偏差、hash 契约导航不一致、错误兜底/业务指标缺失、取消/支付状态机金额一致性、发布可追溯/回滚/供应链、深链接桌台越权。
- minor 主要集中在：可访问性/i18n 自动化门禁、调试通道、性能预算/图片懒加载/无界集合、CSP、服务端错误处理。

## 2. 验证执行记录

| 检查 | 结果 | 证据/说明 |
|---|---|---|
| `npm run lint` | PASS | ESLint 0 warning（--max-warnings 0） |
| `npx tsc -b --noEmit` | PASS | TypeScript 类型检查通过 |
| `npm run build` | PASS | tsc + vite build 成功；JS 340.60 kB / gzip 107.61 kB；最大图片 407.71 kB |
| `PLAYWRIGHT_CHROMIUM_PATH=/opt/browser/chrome npx playwright test` | PASS | 19/19 用例通过（53.0s）；默认 `/opt/chromium.org/chromium/chrome` 不存在，需环境变量覆盖 |
| built artifact smoke（`vite preview` + Playwright） | PASS | `#/home`、`#/menu` 均可渲染；`#/menu` 10 个菜品卡片；另发起 20+ Google Fonts 请求；console 有 1 个未定位 404（疑似 favicon/字体子集，不影响渲染），已记入 NFR-P4 |
| `npm audit --json`（根目录 + server） | PASS | 均为 0 个已知漏洞（前端 total 331；server total 109）；仅代表扫描时点 |
| i18n zh/en key 对比（脚本） | PASS | 两侧各 222 个 key，未发现单侧缺失；无自动化门禁 |
| `grep` 硬编码密钥/危险 sink | PASS | 未发现 hardcoded secret、dangerouslySetInnerHTML、eval/new Function、innerHTML；React 默认转义 |
| Agent 触点扫描 | N/A | 模型/prompt/tool/agent loop/RAG/eval 关键词 0 命中，A8 跳过 |

> 说明：E2E 使用 `npm run dev` 启动的源码模式；built artifact smoke 为本次额外手工执行，未进入 CI。生产构建与 dev 的偏差见 NFR-I6。

## 3. A0 调度与维度覆盖

| 维度 | Skill | 状态 | 档位 | 依据 |
|---|---|---|---|---|
| A1 单测 | `nfr-unit-test` | 已扫描 | T1 | src/ 21 个 TS/TSX 文件；无单测运行器 |
| A2 集成/契约 | `nfr-integration-test` | 已扫描 | I1 | hash 路由 + localStorage 契约；无 compat-impact.yaml |
| A3 可观测 | `nfr-observability` | 已扫描 | O1 | 所有代码路径；无日志/指标/trace |
| A4 可靠性 | `nfr-reliability` | 已扫描 | R1 | 降级路径 + 可选 Express 生命周期；无外部 RPC/DB/MQ |
| A5 性能 | `nfr-performance` | 已扫描（静态） | P2 | 列表渲染/图片/无界集合；无后端压测面 |
| A6 发布 | `nfr-release` | 已扫描 | G1 | GitHub Pages 部署工作流；无数据迁移 |
| A7 安全 | `nfr-security` | 已扫描 | S1 | 用户输入/深链接/依赖/CI 供应链；无服务端业务接口 |
| A8 Agent 质量 | `nfr-agent-quality` | 跳过 | N1 | skip-verified-no-touchpoint：非 AI Agent 产品 |

**拓扑序**：`unit-test / reliability / performance / security` → `observability`（依赖 reliability、security）→ `integration-test`（依赖 reliability、performance、security）→ `release`（依赖 observability、security）；`agent-quality` 跳过。

**确定性 MVP 与人工 override**：

- `nfr-integration-test`、`nfr-release` 的机器路径规则未命中，确定性计划落 `skip-declared-signal-absent`；本报告按公共 hash/localStorage 契约与 `.github/workflows/deploy-pages.yml` 的部署事实人工启用，证据已写入 A0 计划。
- `nfr-performance` 落 `skip-rule-missed`；本报告按全仓 UI 渲染/图片/集合路径人工启用 P2 静态审查。
- `nfr-reliability` 的机器命中含误报（`ServiceSheet` 的 `requests` 是本地数组；`package.json` 是依赖清单）；报告以人工核验后的真实可靠性面为准。
- `nfr-agent-quality` 确定性计划为 `skip-declared-signal-absent`；人工核验确认无任何 Agent 触点，按 `skip-verified-no-touchpoint` 跳过。

## 4. Findings

### A1 单元测试（8 项）

| ID | 级别 | code | 证据 | 问题 | 影响 | 建议 | 验证方式 |
|---|---|---|---|---|---|---|---|
| NFR-U1 | BLOCKER | `missing-test-infra` | `package.json:6` | 仓库无单元测试运行器与 test 脚本，单元级测试无法执行（fail-closed） | orderReducer、hooks、lib 等纯逻辑只能靠 E2E 或人工验证，无法建立变更行覆盖率门禁。 | 引入 Vitest + jsdom + @vitest/coverage-v8，新增 `test` / `test:coverage` 脚本，并在 CI 中执行；从 orderReducer 表驱动用例开始。 | `npm test` 可执行并产出 coverage 报告。 |
| NFR-U2 | MAJOR | `untested-module` | `src/state/orderReducer.ts:27` | 订单 reducer、hash 路由 hook、localStorage/uid 降级工具均无单元测试 | 购物车合并/数量归零/提交/取消/支付/重置、深链接回落、storage 降级等核心状态转换无回归保护。 | 为每个 action 至少一条正例+反例；覆盖 ADD_CART 合并、CHANGE_QTY→0 删除、SUBMIT_ORDER 空购物车 no-op、RESET；为 useViewRoute/hashToView 与 useElderlyMode/utils.uid 补纯函数与 hook 测试。 | coverage 报告中 orderReducer/hooks/lib 行覆盖 ≥80%，关键分支均被执行。 |
| NFR-U3 | MAJOR | `missing-rejection-test` | `src/state/orderReducer.ts:47` | 反例/拒绝路径无对应测试：空购物车提交、数量减到 0、非法 hash、storage 抛错、售罄商品加购 | 异常输入行为未被锁定；后续重构可能把 no-op 改成崩溃，或在 reducer 层绕过售罄校验。 | 为每个拒绝分支写测试并断言状态不变/回落 home/降级内存态；ADD_CART 在 reducer 层校验 soldOut，而不是只靠按钮 disabled。 | 反例测试全部通过；mutation 抽查无未覆盖的拒绝分支。 |
| NFR-U4 | MAJOR | `weak-assertion` | `e2e/super-spicy.spec.ts:137` | NFR-001 用例名声称覆盖“点餐页面和下单流程”，实际只打开两个规格弹窗并按 Escape，从未提交订单 | 下单主链路被误认为已覆盖，回归风险被低估；该用例通过不代表提交订单可用。 | 改名为“锅底规格弹窗可打开”，或补全加购→提交→订单页断言；若保留 NFR 编号需明确验收点。 | 用例名与断言一致，订单页断言存在。 |
| NFR-U5 | MINOR | `missing-boundary-test` | `e2e/super-spicy.spec.ts:105` | REQ-004.4 名为“未选任何辣度时取消，恢复无辣度选中”，但应用默认选中微辣，断言也期望微辣选中；真正的“无辣度”边界未覆盖 | 测试名与行为不一致，AC 口径不清；p3/p4 等无 spicy 选项的菜品未被验证。 | 明确产品口径（默认微辣还是无选择）；重命名用例；补 p3/p4 无辣度选项的规格弹窗测试。 | 用例名/断言/AC 三者一致，无辣度菜品有覆盖。 |
| NFR-U6 | MAJOR | `non-hermetic-test` | `playwright.config.ts:3` | E2E 默认浏览器路径硬编码 `/opt/chromium.org/chromium/chrome`，当前环境不存在；本次需 `PLAYWRIGHT_CHROMIUM_PATH=/opt/browser/chrome` 才能运行 | 测试环境不可移植，CI/新机器上 E2E 直接失败；测试结论依赖未声明的环境变量。 | 优先使用 Playwright 管理的浏览器或 `channel: 'chrome'`；无法下载时在 CI 显式安装/缓存并文档化；启动时给出可读错误。 | 干净环境执行 `npx playwright test` 无需手工改路径。 |
| NFR-U7 | MINOR | `uncatalogued-finding` | `e2e/accessibility-toggles.spec.ts:3` | 无可访问性自动化检查（axe/键盘焦点/对比度）；现有 E2E 只验证语言与老人模式切换（建议短名：missing-accessibility-automation） | Dialog 焦点陷阱、键盘可达性、对比度等 WCAG 风险未被发现；Radix Dialog 的焦点管理没有自动化证据。 | 接入 @axe-core/playwright，对 home/menu/各 Dialog 做扫描；补 Tab/Shift+Tab/Escape 键盘用例。 | axe 扫描 0 serious/critical；键盘用例通过。 |
| NFR-U8 | MINOR | `uncatalogued-finding` | `src/i18n.ts:1` | zh/en 资源无自动化 key 一致性/占位符一致性测试；本次人工核对 222/222 key 对齐，但无门禁（建议短名：missing-i18n-parity-test） | 后续新增文案可能只改一侧，运行时回退中文或直接显示 key；占位符不一致会导致插值缺失。 | 加单测对比 zh/en key 集合与 `{{}}` 占位符；CI 运行；新增文案时强制双写。 | 故意删除一个 en key 或改错占位符时测试失败。 |

### A2 集成/契约测试（7 项）

| ID | 级别 | code | 证据 | 问题 | 影响 | 建议 | 验证方式 |
|---|---|---|---|---|---|---|---|
| NFR-I1 | BLOCKER | `compat-declaration-missing` | `AGENTS.md:10` | A2 激活但仓库缺少 `nfr/compat-impact.yaml`；hash 路由与 localStorage key 属于对外契约，未声明 breaking: none/present 与排查面 | 契约变更无法与声明核对，破坏性变更可能静默发布；消费者/测试无法引用稳定的兼容性结论。 | 新增 `nfr/compat-impact.yaml`，本次基线写 `breaking: none` + `surfaces_checked: [api, storage-format]`；后续契约变更随 PR 更新并写清受影响消费方与迁移路径。 | compat-impact 检查器通过，声明与 diff 一致。 |
| NFR-I2 | MAJOR | `missing-contract-source` | `src/hooks/useViewRoute.ts:7` | 公共 URL hash 路由契约（#/home\|welcome\|menu\|order\|checkout）与 localStorage key 仅存在于代码与文档，无机器可读契约/版本 | 路由增删、默认视图、非法地址回落行为无法被消费方/测试稳定引用；localStorage key 无版本/迁移说明。 | 新增 `contracts/routes.json`（视图枚举、默认值、可达性规则）并由代码与测试共同引用；为 `i18nextLng`/`elderly-mode` 加 schema/版本说明。 | 契约文件与 `VIEWS`/`ViewName` 一致性测试通过。 |
| NFR-I3 | MAJOR | `missing-critical-path-e2e` | `src/components/CheckoutView.tsx:10` | 无“加购→提交订单→履约→结账→支付成功”端到端用例；现有 E2E 只覆盖菜单/路由/可访问性切换 | 结账金额、满 100 减 30 边界、支付成功页、取消退菜等核心链路无回归保护。 | 新增 checkout E2E：小计<100 无折扣、≥100 减 30、支付后成功页、返回订单；覆盖取消请求后的金额口径。 | 新用例在 dev 与 built preview 均通过。 |
| NFR-I4 | MAJOR | `contract-tests-not-gated` | `.github/workflows/deploy-pages.yml:29` | 部署 workflow 只执行 `npm ci` + `npm run build`，不跑 lint/E2E/契约测试 | 测试存在但不在发布门禁中，坏提交可直接上线；E2E 的 19/19 通过只是本地证据。 | 在 deploy 前增加 quality job：`npm run lint`、`npx tsc -b --noEmit`、`npx playwright test`（或至少 smoke），失败则阻止 deploy。 | 故意制造 E2E 失败时 workflow 失败且不部署。 |
| NFR-I5 | MAJOR | `fragile-test-seam` | `e2e/super-spicy.spec.ts:13` | E2E 用 `article` 的 nth + `button` 的 last 定位产品，依赖菜品顺序与 DOM 结构 | 菜品排序/新增按钮变化会让测试静默指向错误产品，产生假通过或难排查失败。 | 用产品名/可访问名或 `data-testid` 定位；把“打开指定菜品规格”封装为按名称查找的 helper。 | 调整菜品顺序后测试仍准确指向目标菜品。 |
| NFR-I6 | MAJOR | `env-deviation-undeclared` | `playwright.config.ts:30` | E2E 跑在 Vite dev server（HMR/源码模式），生产是 `dist` 静态产物 + GitHub Pages 子路径；环境偏差未声明也未在 built artifact 上设门禁 | dev 通过不代表生产构建通过；base './'、静态资源、深链接在部署环境可能不同。本次已手工跑 built preview smoke，关键路由可用，但未进入 CI。 | 增加 built-artifact smoke（`npm run build` + `vite preview` 或静态服务器）并在 CI 跑关键路由；在测试文档声明 dev/prod 偏差。 | built preview 上 `#/home`、`#/menu`、`#/order` 均可渲染；CI 有对应 job。 |
| NFR-I7 | MAJOR | `uncatalogued-finding` | `src/hooks/useViewRoute.ts:47` | 同一 `#/menu` 地址行为不一致：整页加载会自动绑定 A08 并进入菜单；已加载 home 后改 hash 会因 canView 回落 `#/home`（建议短名：hash-contract-navigation-inconsistency） | 深链接/分享链接/浏览器地址栏行为不一致；用户从首页改地址无法进入点菜；契约难以测试。本次已用 Playwright 复现：home 下 `location.hash='#/menu'` 后 URL 仍为 `#/home`。 | 统一策略：要么在 hash 导航时也绑定演示桌台，要么在首页提示需先绑定；为整页加载与客户端 hash 导航两种方式补 E2E。 | 两种进入方式得到一致视图与 URL。 |

### A3 日志/可观测（4 项）

| ID | 级别 | code | 证据 | 问题 | 影响 | 建议 | 验证方式 |
|---|---|---|---|---|---|---|---|
| NFR-O1 | MAJOR | `no-top-level-error-handler` | `src/main.tsx:7` | 无 React ErrorBoundary、`window.onerror`/`unhandledrejection` 兜底；渲染异常会白屏 | 线上异常无兜底 UI、无上报，用户只看到空白页；问题无法定位到组件/状态。 | 加 ErrorBoundary（带重试/返回首页）和全局错误监听，接入可插拔上报；在错误 UI 中展示可复制的诊断 id。 | 注入抛错组件时显示兜底 UI 并上报一次。 |
| NFR-O2 | MAJOR | `silent-error-path` | `src/App.tsx:69` | localStorage/crypto 降级 catch 全部静默吞掉（App.tsx:69、useElderlyMode.ts:24/41、utils.ts:18、index.html:13），无日志/上报 | 无法区分预期的 storage 不可用与真实异常；线上问题不可定位，也无法统计降级发生率。 | 统一 `reportDegraded(feature, error)`：dev 下 console.warn、prod 采样上报；保留降级行为但留痕。 | 模拟 localStorage 抛错时有一次降级上报且主流程继续。 |
| NFR-O3 | MAJOR | `missing-business-metric` | `src/state/orderReducer.ts:46` | 无核心业务指标/事件：提交订单、取消、支付、服务呼叫只在内存与 toast 中体现 | 无法度量下单转化、支付成功率、服务响应时长；灰度/发布没有观测判据（与 A6 的 blind-canary 联动）。 | 定义最小事件 schema 并接可插拔 sink（demo 可 console/本地聚合）；至少记录 order_submitted/cancelled/paid/service_called，产出指标清单供 release 使用。 | 每个动作触发一次结构化事件；指标清单可供 release 使用。 |
| NFR-O4 | MINOR | `no-debug-channel` | `src/App.tsx:53` | 无调试开关/状态检查器；DemoConsole 是业务演示而非诊断通道 | 现场问题只能靠复现，无法查看 reducer 状态与最近动作；排障效率低。 | 加 `?debug=1` 或 localStorage.debug 的状态面板（显示 view/table/cart/order/services 与最近 action）。 | debug 模式下可查看状态且不影响正常用户。 |

### A4 可靠性（4 项）

| ID | 级别 | code | 证据 | 问题 | 影响 | 建议 | 验证方式 |
|---|---|---|---|---|---|---|---|
| NFR-R1 | BLOCKER | `untested-degradation-path` | `src/hooks/useElderlyMode.ts:38` | localStorage 不可用降级与 crypto.randomUUID 降级无测试；E2E 只清空 storage，未模拟抛错 | 降级路径可能已损坏却无人发现；隐私模式/禁用 storage 场景不可验证。 | 单测 mock Storage 抛错；E2E 用 addInitScript 覆盖 localStorage getter 抛错，断言页面仍可用、老人模式走内存态。 | 模拟抛错时 home/menu 正常渲染，切换老人模式仍生效。 |
| NFR-R2 | MINOR | `uncatalogued-finding` | `server/src/index.ts:13` | 可选 Express 服务无 SIGTERM/SIGINT 优雅关闭、无 error middleware、无显式 request/headers timeout（建议短名：no-graceful-shutdown） | 容器滚动/重启时连接被硬断；端口占用等 listen error 无兜底；默认超时依赖 Node 版本。 | 监听 SIGTERM/SIGINT 调 `server.close()`；加 JSON error middleware；显式设置 `requestTimeout`/`headersTimeout`；`app.listen` 加 error 监听。 | 发送 SIGTERM 后进程在超时内退出；占用端口启动有可读错误。 |
| NFR-R3 | MAJOR | `uncatalogued-finding` | `src/components/CheckoutView.tsx:13` | 结账小计包含全部 orderItems；OrderView 仅排除 `cancelState === 'approved'`，但 reducer 只会把取消置为 `requested`，已申请取消的菜品仍会计费（建议短名：cancel-not-reflected-in-billing） | 用户申请退菜后结账金额不扣减，属于金额一致性缺陷；当前无测试覆盖。 | 定义取消审批状态机（requested→approved/rejected）；结账统一排除 requested+approved；补取消→结账 E2E。 | 申请取消后结账金额减少；拒绝取消后恢复计费。 |
| NFR-R4 | MAJOR | `uncatalogued-finding` | `src/state/orderReducer.ts:89` | `PAY` 只置 `paid=true`；后续 `SUBMIT_ORDER` 不清空 paid，新增菜品去结账会直接显示支付成功页（建议短名：paid-state-not-reset） | 二次点单可能被误判为已支付，金额与状态不一致；支付后加菜流程无测试。 | 按订单维度建模支付状态；`SUBMIT_ORDER` 重置 paid 或生成新 orderId；补支付后再点单 E2E。 | 支付后加菜提交进入未支付结账页；旧订单仍显示已支付。 |

### A5 性能（4 项）

| ID | 级别 | code | 证据 | 问题 | 影响 | 建议 | 验证方式 |
|---|---|---|---|---|---|---|---|
| NFR-P1 | MINOR | `missing-budget-assertion` | `package.json:8` | 无 bundle size/Lighthouse/性能预算断言；当前构建 JS 340.60 kB（gzip 107.61 kB），最大图片 407.71 kB | 资源体积/首屏性能回归无法被门禁发现；移动端 LCP 无基线。 | 加 size-limit 或 Lighthouse CI 预算（如 JS gzip <150 kB、LCP <2.5s）；图片转 WebP/AVIF 并懒加载。 | 预算脚本在超限时失败；Lighthouse 报告达标。 |
| NFR-P2 | MINOR | `unbounded-collection` | `src/state/orderReducer.ts:77` | services/orderItems/cart 无上限；服务请求与订单项可无限追加，数量可无限增加 | 长会话内存增长；极端操作下 UI 列表变慢，服务记录无分页/上限。 | 服务历史保留最近 N 条；购物车/订单项设最大行数与单行最大数量；超出给用户提示。 | 达到上限后行为可预期且有提示。 |
| NFR-P3 | MINOR | `uncatalogued-finding` | `src/data/menu.ts:1` | 四张菜品图在模块加载时全部 import 并随首屏请求；`<img>` 未设置 `loading="lazy"`/`decoding="async"`（建议短名：eager-image-loading） | 首屏多下载约 1 MB 图片，移动端 LCP 受影响；无 width/height 存在 CLS 风险。 | 改为按需/懒加载（`loading="lazy"` + `decoding="async"`），提供 WebP/AVIF 与 width/height 防 CLS。 | 首屏仅加载可视区图片；LCP 改善。 |
| NFR-P4 | MAJOR | `uncatalogued-finding` | `src/index.css:1` | 首行 `@import` 远程 Google Fonts（Inter + Noto Sans SC），构建产物仍保留该请求；首屏需先取 CSS 再取 20+ 字体子集，无自托管/预加载/超时降级（建议短名：render-blocking-third-party-fonts） | 在中国网络环境 Google Fonts 常不可达，CSS 请求可能阻塞首屏或长时间等待；第三方请求外发 IP/UA，CSP 需额外放行；字体子集多，移动端 LCP 受影响。 | 自托管字体（仅所需字重/子集）或改用系统字体栈；如保留 CDN，加 `<link rel=preconnect>`、明确 fallback 与超时；在 CSP 中放行必要域名或直接自托管。 | 断网/屏蔽 Google Fonts 时首屏 1s 内用 fallback 字体渲染；Lighthouse 无 render-blocking 第三方请求。 |

### A6 灰度/发布（7 项）

| ID | 级别 | code | 证据 | 问题 | 影响 | 建议 | 验证方式 |
|---|---|---|---|---|---|---|---|
| NFR-G1 | BLOCKER | `missing-release-gate` | `.github/workflows/deploy-pages.yml:29` | 发布链路无质量门禁：仅 `npm ci` + `npm run build`，无 lint/单测/E2E/依赖审计 | 任何能通过构建的提交都会直接发布到 Pages；测试结论未进入发布决策。 | deploy 前加 quality job（lint/tsc/test/E2E/audit），失败不部署；至少对 main 加分支保护要求 check 通过。 | 失败 check 阻止 deploy。 |
| NFR-G2 | MAJOR | `no-manual-promotion` | `.github/workflows/deploy-pages.yml:5` | push main 自动部署，无人工确认/审批；G1 要求 manual-confirm | 误合并/坏提交立即上线，无缓冲；演示仓库可接受，但生产化前必须改。 | 使用 GitHub Environment protection rules/manual approval，或明确将该演示声明为 G2（full-at-once）并记录理由。 | 生产环境需人工 approve 才部署。 |
| NFR-G3 | MAJOR | `blind-canary-criteria` | `.github/workflows/deploy-pages.yml:31` | GitHub Pages 全量原子替换，无灰度阶段、无观测指标/回滚判据 | 无法在小流量验证；出问题只能整体回滚；没有指标可用于判断推进/回滚。 | 至少增加部署后 smoke（HTTP 200 + 关键 JS/文案标记）作为门禁；PR 使用 preview 部署；若无法灰度则声明 G2 并写清回滚判据。 | 部署后自动 smoke 失败会告警/回滚。 |
| NFR-G4 | MAJOR | `missing-rollback-playbook` | `docs/agent-release.md:1` | 发布 runbook 只覆盖部署核验，无回滚步骤/验证/责任人 | 线上坏版本回滚依赖临场操作，恢复时间不可控；数据/静态资源无回滚点说明。 | 补回滚手册：revert commit / 重跑上一成功 workflow / Pages 重新部署；回滚后验证 URL 与关键标记。 | 演练一次回滚并在 5 分钟内恢复。 |
| NFR-G5 | MAJOR | `version-untraceable` | `package.json:4` | 版本号静态 1.0.0，构建未注入 commit SHA，部署产物无法追溯到源码版本 | 线上问题无法定位对应提交；无法做版本对比；无 CHANGELOG/发布记录。 | 构建注入 `VITE_COMMIT_SHA`/`VITE_BUILD_TIME` 并在 meta/version.json 暴露；发布打 tag；维护 CHANGELOG。 | 线上可读取 commit SHA 并与 workflow run 对应。 |
| NFR-G6 | MAJOR | `unpinned-dependency` | `.github/workflows/deploy-pages.yml:24` | GitHub Actions 均按 major tag 引用（checkout@v4 等），未固定 commit SHA | 上游 tag 可被移动，存在供应链篡改风险；构建不可完全复现。 | 固定到 commit SHA，用 Dependabot/Renovate 定期升级；保留注释说明版本。 | workflow 中所有 uses 均为 40 位 SHA。 |
| NFR-G7 | MAJOR | `dependency-source-drift` | `package-lock.json:1` | 同时存在 package-lock.json 与 pnpm-lock.yaml/pnpm-workspace.yaml，CI 用 npm ci，开发者可能用 pnpm；无 `packageManager` 字段 | 两套 lockfile 可能漂移，本地/CI 依赖树不一致；发布可复现性下降。 | 选定一种包管理器，删除另一套 lockfile/workspace 文件；在 package.json 加 `packageManager`。 | CI 与本地安装使用同一 lockfile。 |

### A7 安全（4 项）

| ID | 级别 | code | 证据 | 问题 | 影响 | 建议 | 验证方式 |
|---|---|---|---|---|---|---|---|
| NFR-S1 | BLOCKER | `missing-cve-gate` | `.github/workflows/deploy-pages.yml:29` | CI 无依赖 CVE 门禁（npm audit/Dependabot/SCA）；当前 `npm audit` 0 漏洞，但无持续门禁 | 新依赖漏洞不会阻断发布；当前根目录与 server/ 均为 0 漏洞，但只是时点状态，没有持续门禁。 | 加 Dependabot/`npm audit --audit-level=high` 到 CI；对 server 依赖同样扫描；定期升级。 | 引入已知高危依赖时 CI 失败。 |
| NFR-S2 | MAJOR | `broken-access-control` | `src/App.tsx:42` | 深链接 `#/menu\|order\|checkout` 自动绑定示例桌台 A08，无桌台/会话校验；任何拿到 URL 的人都进入点单上下文 | 演示态可接受；产品化后存在桌台冒用/越权查看风险；与真实桌台二维码绑定模型不一致。 | 生产化时要求签名桌台 token/会话校验后再绑定；深链接不带有效 token 时回首页；在 README 明确演示限制。 | 无 token 深链接不能进入点单；有效 token 可进入。 |
| NFR-S3 | MINOR | `raw-error-in-response` | `server/src/index.ts:3` | 可选 Express 无错误中间件与 NODE_ENV 设置，默认错误处理可能返回堆栈 | 若服务端异常，可能泄露内部路径/堆栈；当前仅 /ping，风险低。 | 加 JSON error middleware，生产设置 `NODE_ENV=production`，只返回通用错误码。 | 抛错时响应不含 stack。 |
| NFR-S4 | MINOR | `uncatalogued-finding` | `index.html:1` | 无 CSP/Referrer-Policy 等安全响应头或 meta；GitHub Pages 无法自定义响应头（建议短名：missing-csp） | 缺少纵深防御；若未来出现注入面，浏览器无 CSP 兜底。 | 加 meta CSP（script-src 'self' 'unsafe-inline' 以兼容内联初始化脚本；style-src 'self' 'unsafe-inline'；font-src 若保留 Google Fonts 需放行 fonts.gstatic.com，最好自托管），并加 referrer 策略；长期迁移到可配置响应头的托管。 | CSP 生效且页面无违规报错。 |

## 5. 跳过维度与原因

| 维度/子项 | skip 语义 | 原因与证据 |
|---|---|---|
| A8 Agent 质量 | `skip-verified-no-touchpoint` | src/server/e2e/package.json 中模型/prompt/tool/agent loop/RAG/memory/eval 关键词 0 命中，依赖无 AI SDK；非 AI Agent 产品。 |
| 数据变更子维（release） | `skip-verified-no-touchpoint` | 无 migrations/schema/SQL/存量数据变更触点。 |
| 外部调用可靠性子项 | `skip-verified-no-touchpoint` | 无应用级 RPC/DB/MQ/HTTP client/WebSocket；浏览器会请求 Google Fonts，已按第三方资源风险记入 NFR-P4，不按应用外部调用处理。 |
| 负载/压测子项 | `skip-verified-no-touchpoint` | 无后端业务接口；性能仅做 P2 静态审查，压测建议以 Lighthouse CI 代替。 |
| OpenAPI/proto 契约子项 | `skip-verified-no-touchpoint` | 仓库无 OpenAPI/proto/GraphQL/事件 schema；契约面改为 hash 路由与 localStorage key。 |
| 单测 AC 映射/dry-run 子项 | `skip-verified-no-touchpoint` | 无产品 spec §3/§5/§7，无法做 AC↔用例映射与 dry-run 判定；不把缺失写成已通过。 |

> 跳过不等于通过；上述维度没有可执行的触点或正本依据，因此未产出 findings，也不计入通过率。

## 6. 风险优先级与建议路线

### P0（发布前必须关闭）

- **NFR-U1** `missing-test-infra` — 仓库无单元测试运行器与 test 脚本，单元级测试无法执行（fail-closed）（package.json:6）
- **NFR-I1** `compat-declaration-missing` — A2 激活但仓库缺少 `nfr/compat-impact.yaml`；hash 路由与 localStorage key 属于对外契约，未声明 breaking: none/present 与排查面（AGENTS.md:10）
- **NFR-R1** `untested-degradation-path` — localStorage 不可用降级与 crypto.randomUUID 降级无测试；E2E 只清空 storage，未模拟抛错（src/hooks/useElderlyMode.ts:38）
- **NFR-G1** `missing-release-gate` — 发布链路无质量门禁：仅 `npm ci` + `npm run build`，无 lint/单测/E2E/依赖审计（.github/workflows/deploy-pages.yml:29）
- **NFR-S1** `missing-cve-gate` — CI 无依赖 CVE 门禁（npm audit/Dependabot/SCA）；当前 `npm audit` 0 漏洞，但无持续门禁（.github/workflows/deploy-pages.yml:29）

### P1（生产化前关闭 / 下一迭代）

- **NFR-U2** `untested-module` — 订单 reducer、hash 路由 hook、localStorage/uid 降级工具均无单元测试（src/state/orderReducer.ts:27）
- **NFR-U3** `missing-rejection-test` — 反例/拒绝路径无对应测试：空购物车提交、数量减到 0、非法 hash、storage 抛错、售罄商品加购（src/state/orderReducer.ts:47）
- **NFR-U4** `weak-assertion` — NFR-001 用例名声称覆盖“点餐页面和下单流程”，实际只打开两个规格弹窗并按 Escape，从未提交订单（e2e/super-spicy.spec.ts:137）
- **NFR-U6** `non-hermetic-test` — E2E 默认浏览器路径硬编码 `/opt/chromium.org/chromium/chrome`，当前环境不存在；本次需 `PLAYWRIGHT_CHROMIUM_PATH=/opt/browser/chrome` 才能运行（playwright.config.ts:3）
- **NFR-I2** `missing-contract-source` — 公共 URL hash 路由契约（#/home|welcome|menu|order|checkout）与 localStorage key 仅存在于代码与文档，无机器可读契约/版本（src/hooks/useViewRoute.ts:7）
- **NFR-I3** `missing-critical-path-e2e` — 无“加购→提交订单→履约→结账→支付成功”端到端用例；现有 E2E 只覆盖菜单/路由/可访问性切换（src/components/CheckoutView.tsx:10）
- **NFR-I4** `contract-tests-not-gated` — 部署 workflow 只执行 `npm ci` + `npm run build`，不跑 lint/E2E/契约测试（.github/workflows/deploy-pages.yml:29）
- **NFR-I5** `fragile-test-seam` — E2E 用 `article` 的 nth + `button` 的 last 定位产品，依赖菜品顺序与 DOM 结构（e2e/super-spicy.spec.ts:13）
- **NFR-I6** `env-deviation-undeclared` — E2E 跑在 Vite dev server（HMR/源码模式），生产是 `dist` 静态产物 + GitHub Pages 子路径；环境偏差未声明也未在 built artifact 上设门禁（playwright.config.ts:30）
- **NFR-I7** `uncatalogued-finding` — 同一 `#/menu` 地址行为不一致：整页加载会自动绑定 A08 并进入菜单；已加载 home 后改 hash 会因 canView 回落 `#/home`（建议短名：hash-contract-navigation-inconsistency）（src/hooks/useViewRoute.ts:47）
- **NFR-O1** `no-top-level-error-handler` — 无 React ErrorBoundary、`window.onerror`/`unhandledrejection` 兜底；渲染异常会白屏（src/main.tsx:7）
- **NFR-O2** `silent-error-path` — localStorage/crypto 降级 catch 全部静默吞掉（App.tsx:69、useElderlyMode.ts:24/41、utils.ts:18、index.html:13），无日志/上报（src/App.tsx:69）
- **NFR-O3** `missing-business-metric` — 无核心业务指标/事件：提交订单、取消、支付、服务呼叫只在内存与 toast 中体现（src/state/orderReducer.ts:46）
- **NFR-R3** `uncatalogued-finding` — 结账小计包含全部 orderItems；OrderView 仅排除 `cancelState === 'approved'`，但 reducer 只会把取消置为 `requested`，已申请取消的菜品仍会计费（建议短名：cancel-not-reflected-in-billing）（src/components/CheckoutView.tsx:13）
- **NFR-R4** `uncatalogued-finding` — `PAY` 只置 `paid=true`；后续 `SUBMIT_ORDER` 不清空 paid，新增菜品去结账会直接显示支付成功页（建议短名：paid-state-not-reset）（src/state/orderReducer.ts:89）
- **NFR-P4** `uncatalogued-finding` — 首行 `@import` 远程 Google Fonts（Inter + Noto Sans SC），构建产物仍保留该请求；首屏需先取 CSS 再取 20+ 字体子集，无自托管/预加载/超时降级（建议短名：render-blocking-third-party-fonts）（src/index.css:1）
- **NFR-G2** `no-manual-promotion` — push main 自动部署，无人工确认/审批；G1 要求 manual-confirm（.github/workflows/deploy-pages.yml:5）
- **NFR-G3** `blind-canary-criteria` — GitHub Pages 全量原子替换，无灰度阶段、无观测指标/回滚判据（.github/workflows/deploy-pages.yml:31）
- **NFR-G4** `missing-rollback-playbook` — 发布 runbook 只覆盖部署核验，无回滚步骤/验证/责任人（docs/agent-release.md:1）
- **NFR-G5** `version-untraceable` — 版本号静态 1.0.0，构建未注入 commit SHA，部署产物无法追溯到源码版本（package.json:4）
- **NFR-G6** `unpinned-dependency` — GitHub Actions 均按 major tag 引用（checkout@v4 等），未固定 commit SHA（.github/workflows/deploy-pages.yml:24）
- **NFR-G7** `dependency-source-drift` — 同时存在 package-lock.json 与 pnpm-lock.yaml/pnpm-workspace.yaml，CI 用 npm ci，开发者可能用 pnpm；无 `packageManager` 字段（package-lock.json:1）
- **NFR-S2** `broken-access-control` — 深链接 `#/menu|order|checkout` 自动绑定示例桌台 A08，无桌台/会话校验；任何拿到 URL 的人都进入点单上下文（src/App.tsx:42）

### P2（持续改进）

- **NFR-U5** `missing-boundary-test` — REQ-004.4 名为“未选任何辣度时取消，恢复无辣度选中”，但应用默认选中微辣，断言也期望微辣选中；真正的“无辣度”边界未覆盖（e2e/super-spicy.spec.ts:105）
- **NFR-U7** `uncatalogued-finding` — 无可访问性自动化检查（axe/键盘焦点/对比度）；现有 E2E 只验证语言与老人模式切换（建议短名：missing-accessibility-automation）（e2e/accessibility-toggles.spec.ts:3）
- **NFR-U8** `uncatalogued-finding` — zh/en 资源无自动化 key 一致性/占位符一致性测试；本次人工核对 222/222 key 对齐，但无门禁（建议短名：missing-i18n-parity-test）（src/i18n.ts:1）
- **NFR-O4** `no-debug-channel` — 无调试开关/状态检查器；DemoConsole 是业务演示而非诊断通道（src/App.tsx:53）
- **NFR-R2** `uncatalogued-finding` — 可选 Express 服务无 SIGTERM/SIGINT 优雅关闭、无 error middleware、无显式 request/headers timeout（建议短名：no-graceful-shutdown）（server/src/index.ts:13）
- **NFR-P1** `missing-budget-assertion` — 无 bundle size/Lighthouse/性能预算断言；当前构建 JS 340.60 kB（gzip 107.61 kB），最大图片 407.71 kB（package.json:8）
- **NFR-P2** `unbounded-collection` — services/orderItems/cart 无上限；服务请求与订单项可无限追加，数量可无限增加（src/state/orderReducer.ts:77）
- **NFR-P3** `uncatalogued-finding` — 四张菜品图在模块加载时全部 import 并随首屏请求；`<img>` 未设置 `loading="lazy"`/`decoding="async"`（建议短名：eager-image-loading）（src/data/menu.ts:1）
- **NFR-S3** `raw-error-in-response` — 可选 Express 无错误中间件与 NODE_ENV 设置，默认错误处理可能返回堆栈（server/src/index.ts:3）
- **NFR-S4** `uncatalogued-finding` — 无 CSP/Referrer-Policy 等安全响应头或 meta；GitHub Pages 无法自定义响应头（建议短名：missing-csp）（index.html:1）

### 建议实施顺序

1. **先建门禁再补用例**：Vitest + coverage、CI quality job（lint/tsc/unit/E2E/audit）、built-artifact smoke；让后续修复有回归保护。
2. **补契约与发布安全**：`nfr/compat-impact.yaml`、路由/localStorage 契约文件、CVE 门禁、Actions SHA 固定、回滚手册与版本注入。
3. **补核心链路测试**：checkout/payment、取消→结账、支付后加菜、service call/respond、sold-out、localStorage 抛错降级、hash 两种进入方式。
4. **补可观测与可靠性**：ErrorBoundary + 全局错误上报、降级事件、业务事件 sink、取消/支付状态机修正、可选 Express 优雅关闭。
5. **性能与安全加固**：图片懒加载/WebP、size-limit/Lighthouse 预算、CSP、无界集合上限、调试面板。

## 7. 限制与假设

- **无产品 spec**：按 L0 影子评审以代码触点裁定；档位取组织示例默认值，不代表产品已声明 T1/I1/O1/R1/P2/G1/S1/N1。
- **全仓基线而非增量 diff**：findings 为当前基线 d20fb65 的存量问题，不区分“本次引入/历史遗留”；`status` 统一标 `new`，未提供 baseline 抑制。
- **静态评审 + 本地执行**：无生产遥测、无真实流量、无压测、无多浏览器/真机矩阵、无渗透测试；性能与安全结论为静态/时点证据。
- **E2E 环境**：默认 Chromium 路径不存在，本次用 `PLAYWRIGHT_CHROMIUM_PATH=/opt/browser/chrome`；built artifact smoke 为手工执行，未进入 CI。
- **A0 规则覆盖**：确定性 MVP 的路径规则未命中 integration/release/performance，本报告已人工 override；这本身是触点规则校准信号，建议在仓库补 `org-standards/touchpoints.yaml` 与 `tiers.yaml`。
- **严重度口径**：按 `tiers.example.yaml` 的 error→blocker / warning→major / info→minor 映射；个别项结合“概念演示”上下文做了降级，已在条目中说明（如 I6、G2、G3、O3）。

---

机器可读 findings 见 `nfr-findings.json`；A0 执行计划见 `nfr-dispatch-plan.json`。
