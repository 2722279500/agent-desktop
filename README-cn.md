# agent-desktop

[English](README.md) | **简体中文**

为 AI 智能体提供计算机操作能力：在 macOS、Windows 和 Linux 上通过操作系统辅助功能树查看并操作桌面应用。

<p>
  <a href="https://vercel.com/labs#labs-products"><img alt="Vercel Labs Product" src="https://img.shields.io/badge/LABS-PRODUCT-0a0a0a.svg?style=for-the-badge&amp;logo=Vercel&amp;labelColor=000000" height="28"></a>
  <a href="https://www.npmjs.com/package/agent-desktop"><img alt="npm version: agent-desktop" src="https://img.shields.io/npm/v/agent-desktop.svg?style=for-the-badge&amp;labelColor=000000" height="28"></a>
  <a href="https://github.com/vercel-labs/agent-desktop/blob/main/LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/github/license/vercel-labs/agent-desktop.svg?style=for-the-badge&amp;labelColor=000000" height="28"></a>
  <a href="https://www.npmjs.com/package/agent-desktop"><img alt="npm downloads per month: agent-desktop" src="https://img.shields.io/npm/dm/agent-desktop.svg?style=for-the-badge&amp;labelColor=000000&amp;label=npm%20downloads" height="28"></a>
</p>

agent-desktop 让 AI 智能体无需截图或像素匹配即可操作计算机。它读取桌面应用的辅助功能树，并以 JSON 形式返回，其中为智能体可操作的每个元素提供一个引用（ref）。智能体通过引用执行点击或输入，再次读取界面以检查结果，如此循环。这个循环运行在你的智能体内部；agent-desktop 本身不含任何模型。它同时以 CLI 和 C 库的形式发布。

快照、剪贴板读取、截图、命令输出和调试产物可能包含私密的桌面内容。请勿将它们放入公开日志或上传。

## 安装

```bash
npm install -g agent-desktop
agent-desktop status                # 平台、权限、支持的操作面
agent-desktop permissions --guide   # macOS：引导你完成辅助功能授权
```

Bun、Yarn 和 pnpm 均可安装同一个包。其中包含适用于 x64 和 ARM64 的原生二进制文件及平台辅助程序。
如需不通过 JavaScript 启动器直接执行，请从
[GitHub Releases](https://github.com/vercel-labs/agent-desktop/releases) 下载对应的原生压缩包，并将辅助程序与可执行文件放在同一目录。

在 macOS 和 Linux 上，也可以使用 Homebrew 安装：`brew install agent-desktop`。目前尚无官方 Scoop 包。
本仓库不再维护自定义的 Homebrew tap 或 Scoop bucket。

发布压缩包及从源码构建的说明见[安装](https://agent-browser.dev/desktop/installation)。

## 快速开始

```bash
agent-desktop snapshot --app Finder -i      # 交互元素，每个都带一个引用
agent-desktop click @s8f3k2p9:e8            # 对该快照中的引用执行操作
agent-desktop snapshot --app Finder -i      # 再次观察以验证
```

每条命令输出一个 JSON 信封（envelope）。以下是精简后的快照：

```json
{
  "version": "2.7",
  "ok": true,
  "command": "snapshot",
  "data": {
    "app": "Finder",
    "snapshot_id": "s8f3k2p9",
    "ref_count": 59,
    "complete": true,
    "tree": {
      "role": "window",
      "name": "Downloads",
      "children": [
        { "role": "treeitem", "name": "Documents", "ref_id": "@s8f3k2p9:e8", "available_actions": ["Click"] }
      ]
    }
  }
}
```

- **引用属于其所属快照。** 单独的 `@e8` 会被拒绝并返回 `INVALID_ARGS`。当界面发生变化时，操作会
  返回 `STALE_REF` 或 `AMBIGUOUS_TARGET`：此时应重新拍摄快照并使用其中的引用。
- **存在多个窗口**时会返回 `AMBIGUOUS_TARGET`；`snapshot` 会在 `error.details` 中列出候选窗口 ID。可通过
  `--window-id` 传入其中一个。
- **密集应用：** 先用 `snapshot --skeleton --app Slack -i --compact` 做整体映射，再用
  `snapshot --root @s8f3k2p9:e3 -i --compact` 深入某个区域。
- **默认无头运行。** 引用操作使用辅助功能 API，不会移动指针或夺取焦点。全局
  `--headed` 标志允许使用物理输入。
- **操作后等待**会观察引用的原始进程。窗口所属的引用会始终绑定其原始窗口，
  包括从表单、警告框、弹出框、聚焦视图或 Linux 菜单中捕获的引用。macOS 应用菜单保留
  其应用所属的操作面，无需文档窗口。等待会读取整个绑定的窗口，因此覆盖层选择器共享其作用域。[等待作用域与结果](https://agent-browser.dev/desktop/configuration#post-action-wait-flags)
  说明了选择器的限制。
- `type`、`set-value` 和 `clipboard-set` 接受 `--stdin` 以接收管道文本，从而避免其出现在进程参数中。请将机密步骤作为独立命令运行；批量 JSON 文本会出现在进程参数中。
- **PowerShell。** 请为每个引用加引号（`'@s8f3k2p9:e8'`），因为单独的 `@token` 是 splatting 运算符。

完整演示见[快速开始](https://agent-browser.dev/desktop/quick-start)。

## 工作原理

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.png">
  <img alt="调用方智能体运行 agent-desktop CLI 或 C 库。二者都通过 agent-desktop-core 和 PlatformAdapter trait 到达编译时选定的一个平台 crate，该 crate 在 macOS 上通过 AX API、在 Windows 上通过 UI Automation、在 Linux 上通过 AT-SPI 读取目标应用。" src="assets/architecture-light.png" width="720">
</picture>

你的智能体调用 CLI，或在进程内调用 C 库。二者运行同一核心，而核心仅通过 `PlatformAdapter` 访问操作系统。每个二进制文件针对一个操作系统构建，并与该系统的辅助功能 API 通信。

## 面向 AI 智能体

二进制文件内置与其版本匹配的指南：

```bash
agent-desktop skills get desktop      # 循环、引用、验证和重试规则
agent-desktop skills get platform     # 你所运行的操作系统上的差异
agent-desktop <command> --help        # 某条命令的标志
```

从 [skills.sh](https://skills.sh/vercel-labs/agent-desktop/agent-desktop) 将技能安装到智能体框架中：

```bash
npx skills add https://github.com/vercel-labs/agent-desktop --skill agent-desktop
```

或将以下内容添加到你的 `AGENTS.md`：

```markdown
使用 `agent-desktop` 查看并操作桌面应用。首次使用前，运行
`agent-desktop skills get desktop` 和 `agent-desktop skills get platform`，并遵循其指引。
```

仅当 `error.disposition.retry` 为 `safe` 时才重试失败的命令。信封、错误码和退出码见 [JSON 输出](https://agent-browser.dev/desktop/json-output)。

### MCP

`agent-desktop mcp` 通过 stdio 将每条命令作为 MCP 工具提供。工具以其命令命名（`desktop_snapshot`、`desktop_click`、`desktop_session_start`），接受该命令的参数，并返回其 JSON 信封：

```json
{ "mcpServers": { "agent-desktop": { "command": "agent-desktop", "args": ["mcp"] } } }
```

传给 `mcp` 的全局标志（如 `--session`、`--headed` 或 `--trace`）适用于每次调用，但 `sandbox exec` 除外，其客户机命令使用自己的标志。未使用 `--session` 启动的服务器会在其自身的 `desktop_session_start` 创建的会话中运行，直到 `desktop_session_end` 或退出。

## 命令

agent-desktop 共有 61 个命令名，其中 57 个为可操作命令。其余四个（`key-down`、`key-up`、`mouse-down`、`mouse-up`）在守护进程能够释放被按住的键或按钮之前拒绝运行。[命令](https://agent-browser.dev/desktop/commands)文档说明了每一条命令。

| 分组 | 命令 |
|---|---|
| 观察 | `snapshot`、`find`、`get`、`is`、`screenshot`、`list-surfaces` |
| 对引用操作 | `click`、`double-click`、`triple-click`、`right-click`、`type`、`set-value`、`clear`、`focus`、`select`、`toggle`、`check`、`uncheck`、`expand`、`collapse`、`scroll`、`scroll-to` |
| 键盘和鼠标 | `press`、`hover`、`drag`、`mouse-move`、`mouse-click`、`mouse-wheel`、`key-down`、`key-up`、`mouse-down`、`mouse-up` |
| 应用和窗口 | `launch`、`close-app`、`list-apps`、`list-windows`、`list-displays`、`focus-window`、`resize-window`、`move-window`、`minimize`、`maximize`、`restore`、`open-system-surface` |
| 通知 | `list-notifications`、`dismiss-notification`、`dismiss-all-notifications`、`notification-action` |
| 剪贴板 | `clipboard-get`、`clipboard-set`、`clipboard-clear` |
| 等待 | `wait` |
| 会话 | `session`、`trace`、`cursor-overlay` |
| 沙箱 | `sandbox` |
| 系统 | `status`、`permissions`、`version`、`batch`、`skills` |

## 平台支持

| 平台 | 要求 | 辅助功能 API |
|---|---|---|
| [macOS](https://agent-browser.dev/desktop/platforms/macos) | macOS 13 或更高版本，Intel 或 Apple Silicon | AX API |
| [Windows](https://agent-browser.dev/desktop/platforms/windows) | Windows 10 1809 或更高版本，x64 或 ARM64 | UI Automation |
| [Linux](https://agent-browser.dev/desktop/platforms/linux) | Ubuntu 24.04 或更高版本，x86_64 或 aarch64，X11 或 Wayland | AT-SPI |

每个平台页面列出了哪些功能可在无头模式下运行、哪些需要 `--headed`、以及哪些会被拒绝。

## C 库

每个发行版都附带 `libagent_desktop_ffi`，因此程序可以在进程内调用 agent-desktop。参见 [C 库文档](https://agent-browser.dev/desktop/ffi)。

```python
import ctypes
lib = ctypes.CDLL("./lib/libagent_desktop_ffi.dylib")
lib.ad_adapter_create.restype = ctypes.c_void_p
lib.ad_adapter_destroy.argtypes = [ctypes.c_void_p]
assert lib.ad_init(7) == 0  # 当头文件的 AD_ABI_VERSION_MAJOR 与库匹配时返回 AD_RESULT_OK
adapter = lib.ad_adapter_create()
lib.ad_adapter_destroy(adapter)
```

## 开发

每个平台适配器只能在其自身的操作系统上构建，因此请将 cargo 的范围限定为主机的包。在 macOS 上：

```bash
HOST_PKGS=(-p agent-desktop-core -p agent-desktop-macos -p agent-desktop -p agent-desktop-ffi)
cargo test "${HOST_PKGS[@]}"
cargo clippy "${HOST_PKGS[@]}" --all-targets -- -D warnings
```

在 Windows 上，使用 `agent-desktop-windows` 替代 `agent-desktop-macos`；在 Linux 上使用 `agent-desktop-linux`。[CONTRIBUTING.md](CONTRIBUTING.md) 列出了所有门禁检查。

## 文档

- [简介](https://agent-browser.dev/desktop)：它是什么以及如何工作
- [快照与引用](https://agent-browser.dev/desktop/snapshots-and-refs)
- [错误与恢复](https://agent-browser.dev/desktop/errors-and-recovery)
- [技能](https://agent-browser.dev/desktop/skills)
- [CONCEPTS.md](CONCEPTS.md)：词汇表
- [CONTRIBUTING.md](CONTRIBUTING.md)、[SECURITY.md](SECURITY.md)、[SUPPORT.md](SUPPORT.md)

## 许可证

Apache-2.0
