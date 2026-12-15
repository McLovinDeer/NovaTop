# NovaTop 完整品牌改造与 macOS 进程 GPU 监控设计

日期：2026-12-15
状态：品牌设计已获用户确认；新增 GPU 范围，等待合并规格审阅
上游基线：`Abdenasser/neohtop` `main` 的 `dab34f5ccd2b1bf3df5d27be60d54301d9953bd2`
目标仓库：`McLovinDeer/NovaTop`

## 1. 目标与成功标准

将 NeoHtop 派生为独立的 NovaTop 桌面系统监控产品。保留现有进程、CPU、内存、GPU、存储、网络、菜单栏 companion、搜索过滤、进程树和 24 套主题等核心功能，不重新设计整体产品架构；在此基础上，为 Apple Silicon macOS 增加无需管理员权限的进程级 GPU 时间占比监控。

完成时应满足：

- 用户可见名称、应用图标、窗口标题、菜单、托盘和关于页面均使用 NovaTop。
- macOS 进程列表可通过现有 GPU 列显示各进程 GPU 时间占比，并支持现有排序与过滤；首次采样或无可用数据时显示“—”。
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

## 9. macOS 进程级 GPU 监控

### 9.1 范围与方案

在现有每进程 GPU 采集模块中增加 `target_os = "macos"` 实现，保留 Linux 的 DRM `fdinfo` 路径，并继续写入现有 `Process.gpu_usage`。Svelte 前端沿用现有 GPU 列、排序、过滤和“—”占位，不另建一套页面或数据模型。

本期支持提供 `AGXDeviceUserClient` 的 Apple Silicon macOS。直接通过 IOKit 遍历 IORegistry，不在应用中调用 `ioreg` 或 `powermetrics` 子进程，不要求 `sudo`，不安装特权 Helper，也不修改系统设置。其他平台及不支持该数据源的 Mac 保持原有行为，无数据时返回 `None`。

选择该方案是因为本机只读探针已经确认无需提权即可从注册表属性读取 `IORegistryEntryID`、`IOUserClientCreator` 和 `AppUsage[].accumulatedGPUTime`，无需 `IOServiceOpen`、`IOConnectCallStructMethod` 或私有 selector。两次约 1 秒的采样能够得到合理且随时间变化的进程 GPU 时间占比，证明该私有但本机可读的数据源满足目标。

### 9.2 采集与数据结构

每次沿用现有进程监控刷新周期执行一次快照，不增加独立高频轮询线程。每个客户端快照至少包含：

- `registry_id: u64`：`IORegistryEntryID`，用于跨采样识别同一个 `AGXDeviceUserClient`。
- `pid: u32`：从 `IOUserClientCreator` 的 `pid N, process name` 前缀解析；无法解析的条目不纳入结果。
- `gpu_time_ns: u64`：对该客户端 `AppUsage` 数组内所有非负 `accumulatedGPUTime` 做受控求和；缺失或类型错误的数组按无数据处理。

采集器保存上一轮的逐客户端快照和单调时钟 `Instant`，而不是只保存按 PID 汇总后的总数。这样，新出现的客户端只建立基线，其历史累计时间不会在下一次刷新中形成虚假峰值；同一 PID 的多个 Metal／OpenGL 客户端则分别计算差值后汇总。若枚举结果意外重复同一 `IORegistryEntryID`，该客户端只处理一次。

推荐将 IOKit 属性读取与纯差值计算分开：平台层负责安全枚举和资源释放，纯函数接收前后快照及 elapsed，输出按 PID 汇总的利用率，以便用固定样例覆盖边界条件。

### 9.3 差值、身份与边界处理

对上一轮和本轮都具有相同 `registry_id` 且 PID 一致的客户端计算：

```text
client_delta_ns = current_gpu_time_ns - previous_gpu_time_ns
process_gpu_usage = sum(valid client_delta_ns) / elapsed_wall_time_ns * 100
```

- 第一次刷新、客户端首次出现或进程身份尚未建立时只记录基线，结果为 `None`，前端显示“—”。若已有客户端的 `AppUsage` 计数器集合发生变化，也重建该客户端基线并跳过本次百分比，避免把新增计数器的历史累计值计为当前使用率。
- 计数器回退、PID 与上一基线不一致、客户端结构不完整或 elapsed 为零时，丢弃对应差值并更新可用基线，不产生负数或异常峰值。
- 客户端退出后清理其旧基线；同一进程其余有效客户端仍可贡献本次差值。没有有效基线或没有可用客户端的进程不保留陈旧百分比。
- 写回进程时继续通过现有 `(pid, start_time)` 身份校验关联当前进程；PID 复用或启动时间变化时不得沿用旧进程的 GPU 数据。
- 时钟使用 `Instant`，累计时间使用纳秒；减法先检查下溢，求和与转换避免溢出和非有限浮点值。
- 该指标是进程所提交 GPU 工作的时间占比，不保证等于顶部设备 `Device Utilization %`，也不承诺与“活动监视器”的历史能耗口径一致。聚合多个客户端时不对不同引擎的重叠时间做无依据的硬件利用率推断。

### 9.4 资源释放与故障降级

IOKit iterator、service 和 CoreFoundation 属性对象必须按所有权规则释放，避免每次刷新泄漏。单个客户端属性缺失或异常只跳过该客户端；整个匹配服务不可用、系统不支持或读取失败时，本轮返回空／不可用结果，不能让进程列表、整机 GPU 指标或应用启动崩溃。错误日志不得在每个刷新周期无上限刷屏。

### 9.5 测试与验收

纯差值计算单元测试至少覆盖：首次采样、正常差值、同 PID 多客户端汇总、重复客户端去重、新客户端历史计数不计入峰值、已有客户端新增计数器时重建基线、客户端退出、计数回退、PID 复用、零 elapsed 和缺失属性。

macOS 本机验收执行两次以上真实采样，确认无需管理员权限，GPU 列能从“—”转为合理数值，排序和过滤可用，进程退出后无陈旧值；使用一个可产生持续 GPU 负载的应用观察数值变化。探针结果只用于交叉检查量级和正负趋势，不要求与顶层设备利用率逐值相等。另做连续刷新检查，确认无明显内存增长或采集导致的刷新卡顿。

## 10. 验证与验收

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
- 在非 sudo 进程中观察至少两次 GPU 采样，确认首帧占位、后续数值、GPU 排序与过滤，并和独立 IORegistry 探针的趋势对照。

## 11. 非目标

- 除第 9 节的 macOS 进程级 GPU 监控外，不新增或删除核心系统监控能力。
- 本期不为 Intel／AMD Mac、Windows 增加新的每进程 GPU 数据源，也不保证读取独立显卡功耗、显存或温度。
- 不重做 UI 布局、导航或主题体系。
- 不搭建后端账号、遥测、自动更新服务器或付费服务。
- 不发布正式安装包、不提交应用商店、不配置跨平台签名证书。
- 不进行与品牌改造或进程级 GPU 采集无关的依赖升级或架构重构。
