# macOS Process GPU Monitoring Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 Apple Silicon macOS 上通过无需提权的 IOKit 注册表采样，为现有进程 GPU 列提供真实 GPU 时间占比，同时保留 Linux 与其他平台行为。

**Architecture:** 保留 `GpuProcessMonitor::new/reset/collect` 和现有 `(pid, start_time)` 写回契约，将平台实现拆到私有子模块。macOS 平台层只负责 IOKit/CF 枚举与资源释放，纯函数负责按 `IORegistryEntryID` 建基线、校验进程身份并计算纳秒差值。

**Tech Stack:** Rust 1.88+、`core-foundation 0.10`、IOKit framework、`Instant`、现有 Svelte 进程 GPU 列。

**Spec:** `docs/superpowers/specs/2026-12-15-novatop-rebrand-design.md` 第 9 节。

## Global Constraints

- 不新增 crate，不调用 `ioreg`、`powermetrics`、`sudo`、Helper、`IOServiceOpen`、`IOConnectCallStructMethod` 或私有 selector。
- 公共 API 保持 `new() -> Self`、`reset(&mut self)`、`collect(&mut self, processes: &[ProcessInfo]) -> HashMap<(u32, u64), f32>`。
- 首次采样、无有效基线或数据源不可用时省略对应 map 条目，使 `gpu_usage == None`；有效空闲计数器返回 `0.0`。
- 不修改前端数据模型、GPU 列语义或顶部设备利用率；不对多引擎重叠时间做硬件利用率推断。
- Linux DRM fdinfo 算法和测试保持不变，其他平台返回空结果。

## Review Focus

- 新增 Metal/OpenGL 计数器带有历史累计值：必须重建该客户端基线，由 Task 3 的计数器集合变化测试覆盖。
- 同 PID 多客户端及重复 registry 条目：前者分别差值后汇总，后者只计一次，由 Task 2/3 测试覆盖。
- PID 复用、客户端退出和计数回退：不得产生陈旧值、负值或异常峰值，由 Task 3 测试覆盖。
- IOKit/CF 早退与属性错误：必须释放对象且只跳过当前客户端，由 Task 2 IOKit/CF 所有权检查与 Task 4 连续刷新验证覆盖。
- 私有数据源暂时不可用：进程列表和整机 GPU 仍工作，由 Task 4 的真实采样与缺失数据源检查覆盖。

---

### Task 1: 平台分派与 Linux 行为保护

**Files:**
- Modify: `src-tauri/src/monitoring/gpu_process_monitor.rs`
- Create: `src-tauri/src/monitoring/gpu_process_monitor/linux.rs`
- Create: `src-tauri/src/monitoring/gpu_process_monitor/unsupported.rs`
- Test: `src-tauri/src/monitoring/gpu_process_monitor/linux.rs` 内现有测试

**Interfaces:**
- Consumes: `crate::monitoring::ProcessInfo { pid, start_time, .. }`。
- Produces: `pub use` 平台私有模块中的 `GpuProcessMonitor`；调用方仍使用 `crate::monitoring::GpuProcessMonitor`。

- [ ] **Step 1: 将现有 Linux 实现原样移动并建立条件分派**

`gpu_process_monitor.rs` 只保留 `#[cfg(target_os = "linux")] mod linux;`、`#[cfg(not(target_os = "linux"))] mod unsupported;` 和对应 `pub use`。把现有 Linux 结构、DRM 解析和测试移到 `linux.rs`，仅调整 `ProcessInfo` import。unsupported stub 暂时也服务 macOS，Task 2 再收窄其 cfg。

- [ ] **Step 2: 运行现有测试与编译检查**

Run: `cargo fmt --manifest-path src-tauri/Cargo.toml -- --check && cargo test --manifest-path src-tauri/Cargo.toml`
Expected: 现有测试和 macOS unsupported stub 均为 PASS。

- [ ] **Step 3: 提交平台分派**

```bash
git add src-tauri/src/monitoring/gpu_process_monitor.rs src-tauri/src/monitoring/gpu_process_monitor/
git commit -m "refactor: isolate per-process GPU platform backends"
```

### Task 2: macOS IOKit 快照解析与安全枚举

**Files:**
- Modify: `src-tauri/src/monitoring/gpu_process_monitor.rs`
- Create: `src-tauri/src/monitoring/gpu_process_monitor/macos.rs`
- Reference: `src-tauri/src/gpu/macos.rs:10-57`
- Test: `src-tauri/src/monitoring/gpu_process_monitor/macos.rs` 内单元测试

**Interfaces:**
- Consumes: Task 1 的平台分派；当前进程身份 `HashMap<u32, u64>`。
- Produces: 私有 `ClientSnapshot { pid: u32, start_time: u64, gpu_time_ns: u64, counter_shape: Vec<String> }`、`collect_client_snapshots(&HashMap<u32, u64>) -> HashMap<u64, ClientSnapshot>`、`parse_creator_pid(&str) -> Option<u32>`、`index_clients(Vec<(u64, ClientSnapshot)>) -> HashMap<u64, ClientSnapshot>`。

- [ ] **Step 1: 写属性解析和去重的失败测试**

测试 `parse_creator_pid("pid 419, WindowServer") == Some(419)`，并拒绝空串、缺 PID、负数和非数字。用 `CFDictionary`/`CFArray` 构造 `AppUsage`：两个非负 `accumulatedGPUTime` 受控求和，缺失/错误类型数组返回 `None`，负值条目跳过，空数组得到 `gpu_time_ns == 0`；`counter_shape` 对 API 名排序并保留重复项。`index_clients` 对重复 `registry_id` 只保留第一条。

- [ ] **Step 2: 验证测试先失败**

Run: `cargo test --manifest-path src-tauri/Cargo.toml monitoring::gpu_process_monitor::macos::tests -- --nocapture`
Expected: 因解析/快照函数尚未实现而 FAIL。

- [ ] **Step 3: 实现属性读取与 IORegistry 枚举**

把分派改为 `#[cfg(target_os = "macos")] mod macos;`，unsupported 收窄为 `not(any(target_os = "linux", target_os = "macos"))`。复用现有 `gpu/macos.rs` 的 FFI/RAII 模式：`IOServiceMatching("AGXDeviceUserClient")`、`IOServiceGetMatchingServices`、`IOIteratorNext`、`IORegistryEntryGetRegistryEntryID`、`IORegistryEntryCreateCFProperty`。用 `IoObject(u32)` 释放 iterator/service，`CFType::wrap_under_create_rule` 管理属性。解析 `IOUserClientCreator` 与 `AppUsage`，只保留当前 `processes` 中存在的 PID，并写入对应 `start_time`；单个异常客户端跳过，整轮失败返回空 map。

- [ ] **Step 4: 运行解析测试和静态检查**

Run: `cargo test --manifest-path src-tauri/Cargo.toml monitoring::gpu_process_monitor::macos::tests && cargo fmt --manifest-path src-tauri/Cargo.toml -- --check`
Expected: PASS；检查所有 IOKit/CF 创建引用均由 RAII 管理。

- [ ] **Step 5: 提交 macOS 快照层**

```bash
git add src-tauri/src/monitoring/gpu_process_monitor.rs src-tauri/src/monitoring/gpu_process_monitor/
git commit -m "feat: read macOS GPU client snapshots"
```

### Task 3: 差值、身份与公开采集 API

**Files:**
- Modify: `src-tauri/src/monitoring/gpu_process_monitor/macos.rs`
- Test: 同文件纯差值测试

**Interfaces:**
- Consumes: Task 2 的 `ClientSnapshot` 和客户端索引。
- Produces: 私有 `calculate_usage(previous: &HashMap<u64, ClientSnapshot>, current: &HashMap<u64, ClientSnapshot>, elapsed_ns: u128) -> HashMap<(u32, u64), f32>`；公共 Task 1 API 的 macOS 实现。

- [ ] **Step 1: 写完整纯差值失败测试**

使用固定 `registry_id`/纳秒快照逐项断言：首次采样为空；1 秒增长 250ms 得 `25.0`；同 PID 两客户端分别 10%/15% 汇总为 `25.0`；新客户端历史值不产生百分比；已有客户端 `counter_shape` 改变时跳过本轮；客户端退出后旧基线消失；回退、PID/start_time 改变、零 elapsed、缺失快照均忽略；零增长产生 `0.0`，所有输出有限且非负。

- [ ] **Step 2: 验证纯差值测试先失败**

Run: `cargo test --manifest-path src-tauri/Cargo.toml monitoring::gpu_process_monitor::macos::tests::usage -- --nocapture`
Expected: 因 `calculate_usage` 尚未实现而 FAIL。

- [ ] **Step 3: 实现受控差值与状态更新**

仅对相同 `registry_id`、相同 `(pid,start_time)`、相同 `counter_shape` 的前后快照执行 `checked_sub`；各客户端先得到 `delta_ns`，按 `(pid,start_time)` 以 `f64` 汇总，再计算 `delta_ns / elapsed_ns * 100`。省略无有效差值的进程。`collect` 每轮用新索引替换旧基线、更新 `Instant`；枚举失败/恢复后自然重建基线。`reset` 清空索引并重启时钟。

- [ ] **Step 4: 运行 GPU 模块及完整 Rust 测试**

Run: `cargo test --manifest-path src-tauri/Cargo.toml monitoring::gpu_process_monitor && cargo test --manifest-path src-tauri/Cargo.toml`
Expected: 全部 PASS；现有进程采样 API 无需修改。

- [ ] **Step 5: 提交差值实现**

```bash
git add src-tauri/src/monitoring/gpu_process_monitor/macos.rs
git commit -m "feat: calculate macOS per-process GPU usage"
```

### Task 4: 真实采样、文档与降级验收

**Files:**
- Modify: `README.md`、`site/content.js` 中 GPU 功能/平台说明（品牌计划落地时同步）
- Modify: `docs/superpowers/plans/2026-12-15-macos-process-gpu.md` 的完成勾选
- Test: 临时只读探针/构建日志，不提交探针二进制

**Interfaces:**
- Consumes: 完整 `GpuProcessMonitor` 和现有采样写回。
- Produces: 可验收的 macOS 构建与数据来源说明；没有新的前端接口。

- [ ] **Step 1: 添加受限真实采样测试或调试断言**

通过现有 `get_processes` 路径在非 sudo 进程执行至少两次间隔约 1 秒的采样；记录首帧无基线、后续有限非负值、进程退出后无旧值。不得新增独立轮询线程或特权配置。

- [ ] **Step 2: 更新说明并运行本机构建**

README/网站说明该值为 Apple Silicon 的进程提交 GPU 工作时间占比，不等于设备利用率或活动监视器能耗。Run: `npm run tauri build`
Expected: exit 0，无签名/公证凭据也可完成本机未签名构建。

- [ ] **Step 3: 做持续刷新与 UI 冒烟**

持续刷新 30 个周期，检查无明显内存增长/卡顿；在 GPU 列验证“—”、后续数值、排序、过滤，并与独立只读 IORegistry 探针比较正负趋势而非逐值相等。

- [ ] **Step 4: 提交验证结果**

```bash
git add README.md site/content.js docs/superpowers/plans/2026-12-15-macos-process-gpu.md
git commit -m "docs: document macOS process GPU metrics"
```
