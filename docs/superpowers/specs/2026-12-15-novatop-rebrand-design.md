# NovaTop 完整品牌改造设计

日期：2026-12-15
状态：设计已获用户确认，等待书面规格审阅
上游基线：`Abdenasser/neohtop` `main` 的 `dab34f5ccd2b1bf3df5d27be60d54301d9953bd2`
目标仓库：`McLovinDeer/NovaTop`

## 1. 目标与成功标准

将 NeoHtop 派生为独立的 NovaTop 桌面系统监控产品。保留现有进程、CPU、内存、GPU、存储、网络、菜单栏 companion、搜索过滤、进程树和 24 套主题等核心功能，不重新设计产品架构。

完成时应满足：

- 用户可见名称、应用图标、窗口标题、菜单、托盘和关于页面均使用 NovaTop。
- npm 包、Rust crate、二进制、bundle identifier、本地配置键、临时目录、环境变量和发布产物使用 NovaTop／novatop。
- GitHub 链接、网站、文档、下载地址、CI 和发布脚本指向 `McLovinDeer/NovaTop`。
- 原项目的 GA、Cloudflare Worker 和桌面遥测不再随 NovaTop 分发，应用不向上游发送分析数据。
- 保留 MIT 许可、Abdenasser 原始版权和清晰的上游署名。
- 现有检查、测试、网站构建、Rust 测试和 macOS Tauri 构建通过。

## 2. 方案选择

采用“完整独立品牌、保留上游同步能力”方案。

不采用仅修改界面文案的换皮方案，因为遗留工程标识会造成包、配置、发布产物和更新渠道不一致。不在本次接入自建 GA、Cloudflare 或签名服务，避免引入账号、密钥和运维依赖。

本地仓库保留：

- `origin`：`https://github.com/McLovinDeer/NovaTop.git`
- `upstream`：`https://github.com/Abdenasser/neohtop.git`

改造按功能边界组织提交，避免无关联重构，以便后续审阅和同步上游修复。

## 3. 品牌与工程身份

统一命名：

| 项目 | 目标值 |
| --- | --- |
| 展示名称 | `NovaTop` |
| 小写工程名 | `novatop` |
| npm 包名 | `novatop` |
| Rust crate | `novatop` |
| bundle identifier | `com.mclovindeer.novatop` |
| 初始品牌版本 | `1.0.0` |
| 本地配置键 | `novatop_config` |
| GitHub 仓库 | `McLovinDeer/NovaTop` |

修改范围包括 `package.json`、锁文件、`src-tauri/tauri.conf.json`、`src-tauri/Cargo.toml`、Rust 菜单与托盘、Svelte 页面与组件、更新检查、设置存储、临时目录前缀、环境变量、CI、发布脚本和文档。

这是新产品身份，不承诺自动继承 NeoHtop 的应用配置、权限或本地存储。NovaTop 使用独立配置，避免继续读写上游产品的数据。

允许保留的 `NeoHtop`／`neohtop` 字样仅限：上游署名、许可证与版权、历史变更记录、派生说明和确实指向上游仓库的同步链接。

## 4. 图标与视觉素材

制作原创“N 字形 + 系统监控脉冲”图标，保持在小尺寸下清晰可辨，不沿用 NeoHtop 幽灵造型。

由同一份高分辨率源图生成 Tauri 所需的 macOS、Windows、Linux、移动端尺寸，以及 favicon、根目录应用图标和网站图标。保留现有 UI 布局和 24 套主题，不额外进行界面重设计。

网站和应用文档中的品牌素材改用 NovaTop；若功能截图包含旧图标或旧名称，应替换为 NovaTop 截图。原作者社区评价不得改写为 NovaTop 用户评价。

## 5. 遥测与隐私

移除桌面遥测模块、构建时 analytics endpoint、GA 中转 Worker、网站 GA、相关隐私开关和首次提示，不将数据发送到原项目账号，也不在本期创建新的收集服务。

隐私文档明确说明 NovaTop 当前版本不收集启动计数、功能使用分析或 GA 数据。系统监控数据继续只在本地处理。

移除遥测后，应用启动、设置、网站和 CI 不得依赖原环境变量或 Worker 健康检查；构建错误不得通过保留上游 endpoint 来规避。

## 6. 网站、文档与发布

网站源文件位于 `site/`，生成产物位于 `docs/`。修改源文件后重新生成产物，canonical、OG、JSON-LD、sitemap 和站内链接统一使用 NovaTop 的 GitHub Pages 地址与仓库地址。

README 保留构建、功能、安装和开发信息，并增加“Based on NeoHtop by Abdenasser”及上游链接。CHANGELOG 顶部记录 NovaTop `1.0.0` 品牌派生，上游历史作为历史记录保留。

发布脚本和 CI 使用 NovaTop 名称及产物模板。检查更新和下载地址指向 `McLovinDeer/NovaTop`。本期只保证配置和构建可用，不创建正式 GitHub Release，不配置或伪造签名、公证、GA、Cloudflare 凭据。

原项目的社区下载量、星级或评价如果无法可靠归属于 NovaTop，则不展示为 NovaTop 数据。

## 7. 许可与署名

`LICENSE` 保留原版权声明 `Copyright (c) 2024 Abdenasser`，并增加 NovaTop 修改部分版权声明。保留 `licenses/` 中依赖许可。README、关于页面和网站页脚提供上游来源。

不重写 Git 历史，不移除上游提交，不将原项目功能或社区背书冒充为 NovaTop 独立成果。

## 8. 错误处理与兼容性

- 更新检查在没有 NovaTop Release 时应沿用现有失败处理，显示无法检查或无可用版本，不崩溃。
- 缺失签名凭据只影响签名发布，不应阻止普通本地开发和预览构建。
- 配置存储改名后使用 NovaTop 默认配置启动，不因不存在旧配置而报错。
- 删除遥测后，相关调用和设置入口一并删除，避免空按钮、无效请求或编译警告。
- 图标生成后检查关键尺寸和格式，确保 Tauri 配置引用的文件均存在。

## 9. 验证与验收

使用 Node.js 22 和 Rust 1.88 以上版本。实施完成后运行：

```sh
npm ci
npm run check
npm run format:check
npm run test:release
npm run test:metrics
npm run build
npm run build:site
npm run release:check
cargo test --manifest-path src-tauri/Cargo.toml
npm run tauri build
```

另外执行：

- 扫描 `NeoHtop`、`neohtop`、原作者 GA ID、原 analytics endpoint 和原仓库链接，逐项确认剩余引用均为有意保留。
- 检查网站生成产物与源代码一致，无失效品牌链接。
- 检查应用包、bundle identifier、二进制和图标元数据。
- 启动 macOS 构建产物做基本冒烟验证：主窗口、设置、关于页面和托盘名称正确，核心监控数据可显示。

## 10. 非目标

- 不新增或删除核心系统监控能力。
- 不重做 UI 布局、导航或主题体系。
- 不搭建后端账号、遥测、自动更新服务器或付费服务。
- 不发布正式安装包、不提交应用商店、不配置跨平台签名证书。
- 不进行与品牌改造无关的依赖升级或架构重构。
