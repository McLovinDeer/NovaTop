# NovaTop Rebrand Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 NeoHtop 派生为独立的 NovaTop 1.0.0，统一应用身份、资源、配置、网站和发布产物，移除上游分析数据链路并保留清晰署名。

**Architecture:** 保留现有 Tauri/Svelte/Rust 产品结构和 MIT 上游历史，以集中元数据替换和针对性测试完成品牌迁移。原生设置继续使用现有 `Preferences` 文件服务；localStorage 仅作为缓存/浏览器存储，改用新键且不读取 NeoHtop 数据。

**Tech Stack:** Tauri 2、Rust 1.88+、SvelteKit、TypeScript、Node.js 22、现有 Node test runner 与 GitHub Actions。

**Spec:** `docs/superpowers/specs/2026-12-15-novatop-rebrand-design.md` 第 1–8、10–11 节。

## Global Constraints

- 固定值：`NovaTop`、`novatop`、`com.mclovindeer.novatop`、`1.0.0`、`novatop_config`、`McLovinDeer/NovaTop`。
- 不迁移 `neohtop_config` 或旧 bundle 配置，不重写 Git 历史，不伪造 NovaTop 社区统计或签名。
- `LICENSE` 保留 `Copyright (c) 2024 Abdenasser` 和 `licenses/`；关于页、README、网站保留上游链接。
- 移除桌面遥测、Cloudflare Worker、GA、usageAnalytics 设置和首次提示，不建立替代数据收集服务。
- 不重做 UI 布局、导航、主题或无关依赖；不创建正式 GitHub Release。

## Review Focus

- 原用户已有 `neohtop_config`：NovaTop 必须按默认配置启动且不读取旧键，由 Task 2 检查覆盖。
- 无 NovaTop Release 的更新检查：显示现有不可用/失败状态而不崩溃，由 Task 1 release 测试与 Task 6 冒烟覆盖。
- 旧 GA/Worker/endpoint 残留：运行代码和生成网站不得继续向上游发送数据，由 Task 3 扫描覆盖。
- 原作者 star、下载和评价：不得作为 NovaTop 数据展示，由 Task 4 内容审查覆盖。
- 图标小尺寸与多窗口/托盘一致性：所有引用文件存在且可辨识，由 Task 5 尺寸检查和 Task 6 应用冒烟覆盖。

---

### Task 1: 核心元数据、crate 与发布名称

**Files:**
- Create: `scripts/branding.test.mjs`
- Modify: `package.json`、`package-lock.json`、`src-tauri/Cargo.toml`、`src-tauri/Cargo.lock`、`src-tauri/tauri.conf.json`
- Modify: `scripts/release.mjs`、`scripts/release.test.mjs`、`.github/workflows/build-check.yml`、`.github/workflows/release.yml`
- Test: `scripts/branding.test.mjs`、`scripts/release.test.mjs`

**Interfaces:**
- Consumes: 当前 release/check-version 和 Tauri bundle 流程。
- Produces: `package.name == "novatop"`、crate `novatop`、binary `NovaTop`、identifier `com.mclovindeer.novatop`、版本 `1.0.0`；后续任务使用这些固定身份。

- [ ] **Step 1: 写失败的元数据与 release 断言**

`branding.test.mjs` 用 `node:test` 读取 JSON/TOML 文本，断言上述固定值。把 release fixtures 中旧 crate、临时目录前缀和 `NeoHtop-*` 产物改为 `novatop`/`NovaTop-*`，保留 hash/删除规则原断言。

- [ ] **Step 2: 验证新测试先失败**

Run: `node --test scripts/branding.test.mjs scripts/release.test.mjs`
Expected: 旧 `neohtop`/`NeoHtop` 元数据导致 FAIL。

- [ ] **Step 3: 替换核心与发布元数据**

更新 npm/crate/lockfile、productName/mainBinaryName/identifier/版本、Cargo description；release 脚本和 CI 中的包名、产物 glob、缓存路径、artifact 名称改为 NovaTop。用 `cargo metadata --manifest-path src-tauri/Cargo.toml --no-deps` 刷新 lockfile，不做无关升级。

- [ ] **Step 4: 运行定向测试**

Run: `node --test scripts/branding.test.mjs scripts/release.test.mjs && npm run release:check`
Expected: PASS；版本一致且 Cargo.lock crate 名正确。

- [ ] **Step 5: 提交身份元数据**

```bash
git add package.json package-lock.json src-tauri/Cargo.toml src-tauri/Cargo.lock src-tauri/tauri.conf.json scripts/branding.test.mjs scripts/release.mjs scripts/release.test.mjs .github/workflows/
git commit -m "feat: establish NovaTop package identity"
```

### Task 2: 运行时品牌、窗口与独立配置

**Files:**
- Modify: `src/lib/constants/index.ts`、`src/lib/stores/settings.ts`、`src/lib/components/AppInfo.svelte`
- Modify: `src-tauri/src/companion.rs`、`src-tauri/src/commands.rs`、`src-tauri/src/native_icons.rs`、`src-tauri/src/monitoring/process_monitor.rs`、`src-tauri/src/preferences.rs`、`src-tauri/src/main.rs`
- Modify: `src/routes/+page.svelte`、`src-tauri/tauri.conf.json`
- Test: `scripts/branding.test.mjs`、Rust preferences 测试

**Interfaces:**
- Consumes: Task 1 的产品身份。
- Produces: `APP_INFO.name/github`、NovaTop 窗口/托盘/About 文案、`novatop_config` 缓存键、NovaTop release API；偏好 `load/persist/merge` 契约不变。

- [ ] **Step 1: 扩展失败断言**

断言 constants 中 `NovaTop` 和 `https://github.com/McLovinDeer/NovaTop`，settings 只包含 `novatop_config` 且不包含 `neohtop_config`，AppInfo 请求 `McLovinDeer/NovaTop/releases`。把 Rust 临时测试目录前缀改为 `novatop-preferences-`。

- [ ] **Step 2: 验证运行时品牌断言先失败**

Run: `node --test scripts/branding.test.mjs`
Expected: 旧 APP_INFO、配置键或 release URL 导致 FAIL。

- [ ] **Step 3: 完成运行时替换**

制作 NovaTop ASCII art；替换托盘 tooltip/菜单、窗口标题、临时文件/目录与环境变量前缀、关于和更新链接。不添加 `neohtop_config` 回退，不改 `settings.json` 文件服务、revision 或多窗口同步算法。

- [ ] **Step 4: 检查前端和 Rust 偏好行为**

Run: `npm run check && cargo test --manifest-path src-tauri/Cargo.toml preferences::tests && node --test scripts/branding.test.mjs`
Expected: PASS；无旧配置读取路径。

- [ ] **Step 5: 提交运行时品牌**

```bash
git add src src-tauri scripts/branding.test.mjs
git commit -m "feat: rebrand NovaTop desktop experience"
```

### Task 3: 移除遥测与分析设置

**Files:**
- Delete: `src-tauri/src/telemetry.rs`、`src/lib/utils/telemetry.ts`、`src/lib/components/AnalyticsNotice.svelte`、`telemetry/`、`scripts/telemetry.test.mjs`
- Modify: `src-tauri/src/main.rs`、`src-tauri/src/desktop.rs`、`src-tauri/src/companion.rs`、`src-tauri/src/preferences.rs`、`src-tauri/build.rs`
- Modify: `src/lib/definitions/default-config.json`、`src/lib/definitions/settings.ts`、`src/lib/types/index.ts`、`src/lib/components/SettingsWindow.svelte`、`src/routes/+page.svelte`
- Modify: `src-tauri/Cargo.toml`、`src-tauri/Cargo.lock`、`package.json`
- Modify: `docs/PRIVACY.md`、`site/privacy/index.html`
- Test: `scripts/branding.test.mjs`、Rust preferences 测试

**Interfaces:**
- Consumes: 现有偏好同步和页面初始化。
- Produces: 无 telemetry state/commands/endpoint/GA；偏好仍支持其余 appearance/behavior 字段，无 `usageAnalytics`。

- [ ] **Step 1: 写无分析链路的失败检查**

在 branding 测试中断言活动源文件和 site 不含 `NEOHTOP_ANALYTICS_ENDPOINT`、`api.neohub.dev`、原 GA ID、`track_usage`、`AnalyticsNotice`、`usageAnalytics`。preferences 测试断言 defaults 无 `usageAnalytics`，含该未知字段的旧 patch 被忽略。

- [ ] **Step 2: 验证检查先失败**

Run: `node --test scripts/branding.test.mjs && cargo test --manifest-path src-tauri/Cargo.toml preferences::tests`
Expected: 现有遥测引用和 usageAnalytics 导致 FAIL。

- [ ] **Step 3: 删除链路并修复偏好事务**

删除 module/state/commands/calls/组件及 Worker；移除仅用于遥测的 `reqwest`/`uuid` 依赖与 build env 引用。`update_preferences` 保留原子 persist 和 revision，但不再调用 telemetry 或执行遥测失败回滚；`read_preferences` 不再 configure。移除 usageAnalytics 类型、默认值和 UI。

- [ ] **Step 4: 更新无遥测隐私说明并验证**

Run: `npm run check && cargo test --manifest-path src-tauri/Cargo.toml preferences::tests && node --test scripts/branding.test.mjs`
Expected: PASS；扫描无活动上游 analytics 引用，其余设置行为不变。

- [ ] **Step 5: 提交遥测移除**

```bash
git add -A src src-tauri scripts package.json package-lock.json telemetry docs/PRIVACY.md site/privacy/index.html
git commit -m "feat: remove upstream analytics from NovaTop"
```

### Task 4: 网站、文档、署名与生成产物

**Files:**
- Modify: `README.md`、`CHANGELOG.md`、`LICENSE`、`site/` 源文件与元数据、`docs/` 生成文件
- Modify: `scripts/build-site.mjs`、`scripts/refresh-site-release.mjs`、`scripts/refresh-site-stats.mjs`（仅当仍引用上游品牌数据）
- Test: `scripts/branding.test.mjs`

**Interfaces:**
- Consumes: Task 1/3 的仓库 URL 和无遥测政策。
- Produces: NovaTop 文档、上游归属、无伪造统计的网站；生成器继续输出 `docs/`。

- [ ] **Step 1: 替换品牌并明确归属**

README 添加 “Based on NeoHtop by Abdenasser” 与上游链接；CHANGELOG 顶部记录 NovaTop 1.0.0 派生，旧历史保留；LICENSE 增加 NovaTop 修改版权且保留原声明。网站 canonical/OG/JSON-LD/sitemap/下载链接使用 `McLovinDeer/NovaTop` 和 `mclovindeer.github.io/NovaTop`。

- [ ] **Step 2: 清理不可归属的社区内容**

移除或明确标注为 NeoHtop 历史的 star/download/testimonial，不改写成 NovaTop 用户评价；将 GA/Worker 隐私描述替换为“不收集启动或功能分析数据”。

- [ ] **Step 3: 重新生成并扫描**

Run: `npm run build:site && npm run test:release && rg -n 'NeoHtop|neohtop|Abdenasser|api\.neohub\.dev' README.md site docs scripts/branding.test.mjs`
Expected: 构建 exit 0；剩余旧名称只在署名、派生说明或测试的有意匹配中。

- [ ] **Step 4: 提交文档与网站**

```bash
git add README.md CHANGELOG.md LICENSE site docs scripts
git commit -m "docs: publish NovaTop identity and attribution"
```

### Task 5: 原始图标与静态品牌资源

**Files:**
- Create/Replace: `app-icon.png`
- Replace: `src-tauri/icons/`、`static/`、`site/` 中被引用的应用图标/OG 品牌资源
- Modify: 仅当资源路径变化的 HTML/Svelte/site metadata

**Interfaces:**
- Consumes: Tauri `bundle.icon` 列表和网站资源路径。
- Produces: 1024×1024 原始 NovaTop 图标及全套派生 ICNS/ICO/PNG。

- [ ] **Step 1: 生成并检查原始图标**

使用图像生成工具制作原创 NovaTop 标志：深色背景、清晰 N/上升监控线、无文字小标，保留边缘安全区；输出 `app-icon.png`。Run: `sips -g pixelWidth -g pixelHeight app-icon.png`
Expected: 1024×1024。

- [ ] **Step 2: 生成全套图标**

Run: `npx tauri icon app-icon.png`
Expected: `src-tauri/icons/` 中配置引用的 32、128、128@2x、ICNS、ICO 全部更新；同步 static/site 使用的产品图标，不替换第三方进程图标。

- [ ] **Step 3: 检查格式、引用与视觉辨识**

Run: `file src-tauri/icons/icon.icns src-tauri/icons/icon.ico src-tauri/icons/32x32.png && npm run build:site`
Expected: 格式正确、构建 exit 0；人工查看 32px、128px 和 OG 预览无裁切/旧图标。

- [ ] **Step 4: 提交品牌资源**

```bash
git add app-icon.png src-tauri/icons static site docs
git commit -m "feat: add original NovaTop iconography"
```

### Task 6: 统一回归与 macOS 包验收

**Files:**
- Modify: `docs/superpowers/plans/2026-12-15-novatop-rebrand.md` 完成勾选
- Inspect: `src-tauri/target/release/bundle/`、构建/测试日志

**Interfaces:**
- Consumes: 品牌五个任务及 GPU 计划的最终提交。
- Produces: 可重复的完整验证证据；不发布 Release。

- [ ] **Step 1: 安装并运行完整静态/单元验证**

Run: `npm ci && npm run check && npm run format:check && npm run test:release && npm run test:metrics && npm run build && npm run build:site && npm run release:check && cargo test --manifest-path src-tauri/Cargo.toml`
Expected: 每步 exit 0；若某步失败，先检查实际错误并修复，不跳过。

- [ ] **Step 2: 构建本机 macOS 包**

Run: `npm run tauri build`
Expected: exit 0；产物名/bundle 使用 NovaTop，identifier 为 `com.mclovindeer.novatop`，不要求签名或公证。

- [ ] **Step 3: 运行应用与网站冒烟**

启动未提权构建产物，检查主窗口、设置、关于、托盘、进程/CPU/内存/存储/网络/GPU、配置重启持久化、无 Release 时更新失败处理；确认无 analytics 网络请求。检查生成网站链接和图标；若现有截图仍含旧品牌，替换为 NovaTop 截图并重新运行 `npm run build:site`。

- [ ] **Step 4: 最终残留审查**

Run: `rg -n 'NeoHtop|neohtop|NEOHTOP|G-13NKKBJ8FJ|api\.neohub\.dev' --glob '!target/**' --glob '!node_modules/**' --glob '!Cargo.lock' .`
Expected: 每条剩余引用都能解释为上游署名、派生历史、测试禁用串或有意文档；活动代码无旧品牌/分析链路。

- [ ] **Step 5: 提交最终验证记录**

```bash
git add docs/superpowers/plans/2026-12-15-novatop-rebrand.md docs/superpowers/plans/2026-12-15-macos-process-gpu.md static site docs
git commit -m "docs: record NovaTop verification"
```
