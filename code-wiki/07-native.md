# 07 · 原生模块（native/）

[← 返回导航](README.md) · 上一篇：[06-shared.md](06-shared.md) · 下一篇：[08-mobile.md](08-mobile.md)

24 个原生模块，四类构成：Rust crate（4）、C/ObjC/Swift 独立二进制（~11）、Node N-API addon（~6）、脚本运行时（~3）。**除 N-API addon 外，全部以独立二进制经子进程/RPC 调用**，而非链接进 Node。

## 1. 模块清单

### Rust crate（各自独立 Cargo 工程，互不依赖）

| 模块 | 职责 |
|---|---|
| [orca-terminal-host](../native/orca-terminal-host) | 瘦 PTY 宿主：持有 OS PTY 句柄、子进程 I/O、进程树检查；会话逻辑留在 TS daemon |
| [orca-sidecar](../native/orca-sidecar) | 文件监视 sidecar：原生 watch → 合并 → NDJSON 流式回传 |
| [windows-cli-launcher](../native/windows-cli-launcher) | 原生 CLI 启动器（bin 名 `orca`/`orca-administrator-restart`）：规避 `.cmd` 重解析问题与 MSIL 杀软误报 |
| [windows-agent-hook](../native/windows-agent-hook) | agent hook 回执二进制：替代 `.cmd`+`curl` 的每事件进程开销 |

### C / Objective-C / Swift 二进制

| 模块 | 语言 | 职责 |
|---|---|---|
| [worktree-cow-clone](../native/worktree-cow-clone) | C | APFS `clonefile` / Linux `FICLONE` 的 CoW worktree 克隆器 |
| [journal-file-lock](../native/journal-file-lock) | C | 持有 SQLite 主库文件锁并安全移除 journal 的独占锁工具 |
| [provider-exec](../native/provider-exec) | C | POSIX provider CLI 的门控 exec 父进程（fd 4-7 协议、subreaper、owner-pipe watcher） |
| [wayland-clipboard](../native/wayland-clipboard) | C | Wayland/X11 剪贴板桥 |
| [keyboard-layout-macos](../native/keyboard-layout-macos) | Swift | 快照键盘布局按键字符映射 |
| [menu-bar-macos](../native/menu-bar-macos) | Swift | 菜单栏图标/状态原生驻留进程 |
| [notification-status-macos](../native/notification-status-macos) | Swift | 读 UNUserNotificationCenter 授权状态 |
| [process-footprint-macos](../native/process-footprint-macos) | Swift | 遍历用户进程 `phys_footprint` 内存 |
| [socket-owner-macos](../native/socket-owner-macos) | Swift | 判断本用户哪个进程持有某 TCP 连接 |
| [macos-history-swipe](../native/macos-history-swipe) | Swift | 三指回滑事件抬升（DO 入口之一） |
| [macos-menu-dead-key](../native/macos-menu-dead-key) | Swift | macOS 死键崩溃的 N-API 补丁 |

### Node N-API addon（node-addon-api + binding.gyp）

`macos-shipit-scheduling`（Squirrel ShipIt 调度）、`windows-notifications` / `windows-power` / `windows-registry` / `windows-security`（包名 `@orca/windows-*`，经 [pnpm-workspace.yaml](../pnpm-workspace.yaml) 显式挂载，避免 `file:` 重链接与 node-gyp 竞态）。

### 脚本运行时（作为资源打包）

| 模块 | 职责 |
|---|---|
| [computer-use-linux](../native/computer-use-linux) | Python/AT-SPI 的 computer use 桥 |
| [computer-use-macos](../native/computer-use-macos) | SwiftPM 包 `OrcaComputerUseMacOS` |
| [computer-use-windows](../native/computer-use-windows) | PowerShell + P/Invoke |
| [linux-launcher-badge](../native/linux-launcher-badge) | Python：Unity LauncherEntry 任务栏角标 |

## 2. 深入案例

### 2.1 orca-terminal-host

两种被调用方式：stdio 桥（`--pty-bridge`）或 detached 服务模式（`--listen` Unix socket/命名管道 + 0o600 token 文件 + `getpeereid` peer UID 校验）。

- 帧协议 `pty-bridge-v1`：`[u32 BE len][u8 kind][payload]`，16 MiB 上限（[src/wire.rs#L4](../native/orca-terminal-host/src/wire.rs)，`read_frame` L20）。
- Unix 直接 `libc::openpty`（[src/unix_pty.rs#L495](../native/orca-terminal-host/src/unix_pty.rs)）；Windows 直接 `CreatePseudoConsole` FFI（[src/windows_conpty.rs#L838](../native/orca-terminal-host/src/windows_conpty.rs)）。
- 支持 daemon 热切换：`prepare_handover`（[src/server.rs#L569](../native/orca-terminal-host/src/server.rs)，4 MiB 缓冲冻结流）。
- Node 侧客户端 [src/main/pty/rust-pty-host/rust-pty-host-client.ts#L216](../src/main/pty/rust-pty-host/rust-pty-host-client.ts) `spawnPty`；二进制定位顺序：`ORCA_TERMINAL_HOST_BIN` env → 打包资源 → `.build/`；失败回退 node-pty（`ORCA_USE_RUST_PTY_HOST=0` 可强制）。

### 2.2 orca-sidecar（文件监视）

`orca-sidecar watch`（[src/main.rs#L21](../native/orca-sidecar/src/main.rs)）：macOS FSEvents（notify crate）、Linux inotify、Windows `ReadDirectoryChangesW`。特性：路径过滤与 `.git` shallow 模式（[src/filter.rs](../native/orca-sidecar/src/filter.rs)）、50ms 合并与有界背压（[src/watcher.rs#L283](../native/orca-sidecar/src/watcher.rs) `run_watch_loop`）、投递健康金丝雀（[src/canary.rs#L132](../native/orca-sidecar/src/canary.rs)）。

被主进程的 watcher 子进程拉起（[watcher-process/child-lifecycle/parcel-watcher-child-launch.ts#L92](../src/main/ipc/filesystem/watcher-process/child-lifecycle/parcel-watcher-child-launch.ts)），NDJSON 转为 `WatcherToHostMessage` 再中继给主进程与渲染层；二进制缺失/失败回退 Node watcher 子进程；standalone Bun orcad 没有 `@parcel/watcher`，只能用它。

### 2.3 worktree-cow-clone（C，~1500 行）

三个子命令：`probe`（探测双方路径是否同 CoW 卷，[main.c#L516](../native/worktree-cow-clone/main.c)）、`clone-tree`、`clone-worktree`（[main.c#L1312](../native/worktree-cow-clone/main.c)）。

流程：校验 srcIndex 格式并拒绝已初始化子模块 → CoW 克隆干净锁定的模板 worktree（Linux 逐文件 `FICLONE` ioctl，回退错误码 12 走 Git fallback）→ 写 `dstDir/.git` → 并行（≤8 worker）校验 index 条目 → 原地 patch index stat 字段、重算校验和、原子替换 → 全或无（失败删 dstDir）。TS 封装：[worktree-cow-clone-helper.ts#L253](../src/main/git/worktrees/creation/worktree-cow-clone-helper.ts) `cloneWorktreeWithCowHelper`。

## 3. Cargo 依赖

四个 Rust crate **互不依赖**（无 path 依赖）：

- `orca-terminal-host`：`serde`、`serde_json`、`libc`（unix）。PTY/ConPTY 全手写 FFI，无第三方 PTY 库；release `opt-level="z"` + LTO + strip。
- `orca-sidecar`：`regex`、`serde`、`serde_json`、`libc`、`notify`（非 Linux）、`inotify`（Linux）。
- `windows-cli-launcher` / `windows-agent-hook`：**零运行时依赖**（纯 std），仅 build-dep `winresource`。

## 4. 编译与分发

- Rust 二进制统一走 [config/scripts/native-build/rust-binary-build.mjs](../config/scripts/native-build) `buildRustBinary`（按 TARGETS/musl 表选 triple、glibc floor 校验、PE 导入 DLL 检查）；平台分发 [composition/build-native-for-platform.mjs#L9](../config/scripts/native-build/composition/build-native-for-platform.mjs)。
- N-API addon 用 `@electron/rebuild`（[node-addons/rebuild-native-deps.mjs](../config/scripts/native-build/node-addons)）；产物发布到不可变的 `build/orca-napi-<platform>-<arch>/`，加载端校验 `contractVersion`。
- 打包进入应用的两条路（[config/electron-builder.config.cjs](../config/electron-builder.config.cjs)）：
  1. **afterPack 即时构建**：worktree-cow-clone、orca-sidecar、orca-terminal-host 写入 `native/*/.build/<platform>-<arch>/`；
  2. **extraResources 拷贝**：Windows `resources\bin\orca.exe` 等；macOS `Contents/MacOS/` 下各 Swift helper 与 `orca-provider-exec`；Linux `resources/bin` 下 wayland-clipboard、runtime.py 等。
- CI 在 `.github/workflows/rust-native.yml` 对每个 crate 跑 clippy `-D warnings` + cargo test。

## 5. 关键类型与函数速查

| 名称 | 位置 | 职责 |
|---|---|---|
| `PROTOCOL_VERSION` | [orca-terminal-host/src/main.rs#L23](../native/orca-terminal-host/src/main.rs) | "pty-bridge-v1" 协议常量 |
| `CommandOp` | [orca-terminal-host/src/main.rs#L66](../native/orca-terminal-host/src/main.rs) | daemon→host 命令枚举 |
| `PtySession.spawn` | [orca-terminal-host/src/pty_session.rs#L283](../native/orca-terminal-host/src/pty_session.rs) | 单 PTY 会话生命周期与派生 |
| `OutboundHub` | [orca-terminal-host/src/server.rs#L281](../native/orca-terminal-host/src/server.rs) | 多控制器事件扇出与缓冲 |
| `prepare_handover` | [orca-terminal-host/src/server.rs#L569](../native/orca-terminal-host/src/server.rs) | 热切换冻结流并缓冲输出 |
| `run_watch_loop` | [orca-sidecar/src/watcher.rs#L283](../native/orca-sidecar/src/watcher.rs) | sidecar 主循环（合流/背压） |
| `Canary::start` | [orca-sidecar/src/canary.rs#L132](../native/orca-sidecar/src/canary.rs) | 投递健康探针 |
| `cmd_clone_worktree` | [worktree-cow-clone/main.c#L1312](../native/worktree-cow-clone/main.c) | CoW worktree 全流程 |
| `cloneWorktreeWithCowHelper` | [src/main/git/.../worktree-cow-clone-helper.ts#L253](../src/main/git/worktrees/creation/worktree-cow-clone-helper.ts) | TS 侧封装（probe/回退） |
| `spawnPty` | [src/main/pty/rust-pty-host/rust-pty-host-client.ts#L216](../src/main/pty/rust-pty-host/rust-pty-host-client.ts) | Node 端经 RPC 派生 PTY |
| `nativeRuntimeModules` | [native-build/node-addons/native-build-entry.cjs#L18](../config/scripts/native-build/node-addons/native-build-entry.cjs) | 声明需按 Electron ABI 重编的模块集 |
