# 本机工具、运行环境与 MCP 登记规范（脱敏模板）

> **模板说明**：本文件为公开分享的脱敏规范模板，已移除个人系统用户名与私人应用条目。在本地接入 `inverx` Skill 前，请将路径中的示例盘符、`%USERPROFILE%` 及具体版本号替换为您本机实际验证通过的路径与版本，并运行自检确认。

## 先遵守这些规则

1. 在安装、启动或配置本机工具前，先读完本文档并核对目标路径。
2. 目录隔离原则（示例以 D 盘承载工具与缓存，保持系统盘整洁）：
   - 应用与运行时优先放在 `D:\Apps`（避免受系统权限保护目录影响便携更新）；
   - 已独立安装的桌面工具（如 VS Code、Reqable、模拟器等）原地保留并登记真实入口；
   - 便携工具、专用启动脚本、稳定配置和 MCP 公共入口统一放在 `D:\Work\Tools`；
   - 应用缓存和临时文件统一放在 `D:\temp`；
   - 代码与项目统一放在 `D:\Work`。
3. 不要为了清理系统盘而全局篡改系统或用户的 `USERPROFILE`、`APPDATA`、`LOCALAPPDATA`、`TEMP` 或 `TMP`。优先使用每个工具的专用启动脚本和工具专属环境变量。
4. 不要自动删除用户下载的安装包、压缩包、样本或工具目录（安装包统一保存在 `D:\Download`）。
5. 工具或 MCP 服务变更后，只有在**路径、版本或 `--verify` 启动脚本、数据目录**均验证通过后，才更新本文档。

## 目录约定（示例）

| 用途 | 示例路径 | 说明 |
|---|---|---|
| 代码和项目 | `D:\Work\<project>` | 每个实际任务一个独立目录。 |
| 本机整理与说明 | `D:\Work\Computer` | 本文件副本、备份目录与环境维护脚本。 |
| 安装版软件与运行时 | `D:\Apps` 及其下级目录 | JDK、Python、Node.js、Git、IDE、数据库等基础环境。 |
| 便携工具与专用配置 | `D:\Work\Tools` | 便携工具、专用启动脚本、稳定配置。 |
| MCP 统一启动入口 | `D:\Work\Tools\MCP` | 供多个 Agent 客户端共用的 MCP 启动脚本与配置模板。 |
| 通用缓存和临时文件 | `D:\temp` | 应用缓存、包缓存和工具临时文件。 |
| 安装包归档 | `D:\Download` | 官方安装包、MSI、ZIP 与插件归档。 |

---

## 基础环境与分析工具清单（示例）

> 以下版本与路径为参考配置范式，实际使用时请替换为本机核验后的真实信息。

| 工具 | 示例版本 | 程序或日常入口（示例） | MCP 能力（Agent 调用方式） |
|---|---:|---|---|
| Temurin JDK | 21 LTS | `D:\Apps\Eclipse Adoptium\jdk-21\bin\java.exe` | 基础运行时（`JAVA_HOME` 固定指向此处） |
| Python | 3.14 | `D:\Apps\Python314\python.exe` | 基础运行时（`PIP_CACHE_DIR=D:\temp\pip`，`PYTHONPYCACHEPREFIX=D:\temp\python-pycache`） |
| uv | 0.13 | `D:\Work\Tools\uv\uv.exe` / `uvx.exe` | Python 工具与 MCP 运行器（缓存位于 `D:\temp\uv\cache`） |
| Node.js / npm | Node 26 LTS | `D:\Apps\nodejs\node.exe` / `npm.cmd` | 全局包位于 `D:\Work\Tools\Node\npm-global`，缓存位于 `D:\temp\npm` |
| Git | 2.x | `D:\Apps\Git\cmd\git.exe` | Agent 直接调用 `git` CLI |
| Visual Studio Code | 1.x | `D:\Work\Tools\VSCode\Start-VSCode.cmd` | 作为 MCP 客户端登记所需 MCP 服务 |
| Reqable | 3.x | `D:\Reqable\Reqable.exe` | **自带 `mcp-server.exe`** → `D:\Work\Tools\MCP\reqable\Start-Reqable-MCP.cmd` |
| JADX (GUI + CLI) | 1.5.x | GUI：`D:\Work\Tools\Reverse\JADX\Start-JADX.cmd`<br>CLI：`D:\Work\Tools\Reverse\JADX\JADX-CLI.cmd` | **安装 `jadx-ai-mcp` 插件** → `D:\Work\Tools\MCP\jadx\Start-JADX-MCP.cmd` |
| Ghidra | 12.x | `D:\Work\Tools\Reverse\Ghidra\Start-Ghidra.cmd` | **安装 `GhidraMCP` 扩展** → `D:\Work\Tools\MCP\ghidra\Start-Ghidra-MCP.cmd` |
| x64dbg | Latest | `D:\Work\Tools\Reverse\x64dbg\Start-x64dbg.cmd` | **安装 `x64dbg-MCP-Server` 原生插件** → `D:\Work\Tools\MCP\x64dbg\Start-x64dbg-MCP.cmd` |
| Detect It Easy (DIE) | 3.x | `D:\Work\Tools\Reverse\DIE\Start-DIE.cmd` | Agent 直接调用命令行 / GUI |
| Frida + frida-tools | 17.x / 14.x | `D:\Work\Tools\Frida\.venv\Scripts\frida.exe` | **同环境内置 `frida-mcp`** → `D:\Work\Tools\MCP\frida\Start-Frida-MCP.cmd` |
| Apktool | 3.x | `D:\Work\Tools\Android\Apktool\Apktool.cmd` | Agent 直接调用命令行包装器 |
| Android SDK / ADB | Platform Tools | `D:\Work\Tools\Android\bin\adb.cmd` | **安装 `@mobilenext/mobile-mcp`** → `D:\Work\Tools\MCP\android\Start-Android-MCP.cmd` |
| scrcpy / Escrcpy | Latest | `D:\Work\Tools\Android\Scrcpy\Start-Scrcpy.cmd` | 复用 Android SDK ADB |
| Apache Maven | 3.9.x | `D:\Work\Tools\Maven\bin\mvn.cmd` | Agent 直接调用 `mvn` CLI |
| Gradle | 8.x | `D:\Work\Tools\Gradle\bin\gradle.bat` | 使用指定 JDK；Agent 直接调用 Gradle CLI |
| IntelliJ IDEA | 2026.x | `D:\Work\Tools\JetBrains\IntelliJ IDEA\Start-IntelliJ-IDEA.cmd` | **IDE 内置 MCP Server**（`Settings -> Tools -> MCP Server` 开启） |
| PyCharm | 2026.x | `D:\Apps\PyCharm\bin\pycharm64.exe` | Python IDE；未登记独立 MCP 入口 |
| Android Studio | 2026.x | `D:\Work\Tools\Android\Android Studio\Start-Android-Studio.cmd` | 配合 `android` MCP 与 Gradle / ADB CLI |
| MySQL Community Server | 8.4 LTS | `D:\Work\Tools\MySQL\Open-MySQL-Console.cmd` | **安装 `@benborla29/mcp-server-mysql`（默认只读）** → `D:\Work\Tools\MCP\mysql\Start-MySQL-MCP.cmd` |
| Playwright MCP | Latest | `D:\Work\Tools\MCP\playwright\Start-Playwright-MCP.cmd` | 独立隔离 Chromium 浏览器 MCP |
| 7-Zip | 26.x | `D:\Work\Tools\7zip\7z.exe` | 便携命令行解压工具 |

---

## MCP 服务与多 Agent 客户端接入指南（统一维护范式）

推荐将所有 MCP 服务封装为 `D:\Work\Tools\MCP\<服务名>\Start-*-MCP.cmd` 统一 `stdio` 启动脚本（保证零控制台噪音、缓存与临时文件固定落数据盘）。任何支持 MCP 的 Agent 客户端只需指向这些统一脚本，无需重复配置环境。

### 1. 9 个统一 MCP 启动入口说明

| MCP 名称 | 统一启动脚本 (`command`) | 工作方式与前置条件 |
|---|---|---|
| `reqable` | `D:\Work\Tools\MCP\reqable\Start-Reqable-MCP.cmd` | 调用 `D:\Reqable\mcp-server.exe --scope all`。使用抓包控制功能前先启动 Reqable。 |
| `jadx` | `D:\Work\Tools\MCP\jadx\Start-JADX-MCP.cmd` | 连接 `jadx-ai-mcp` 插件（默认监听 `http://127.0.0.1:8650`）。分析 APK 前先在桌面 JADX 中打开样本。 |
| `ghidra` | `D:\Work\Tools\MCP\ghidra\Start-Ghidra-MCP.cmd` | 通过桥接程序连接 Ghidra 的 `GhidraMCP` 插件（默认 `http://127.0.0.1:8080/`）。首次在 CodeBrowser 中启用 `GhidraMCPPlugin` 即可自动监听。 |
| `x64dbg` | `D:\Work\Tools\MCP\x64dbg\Start-x64dbg-MCP.cmd` | 通过本地 `stdio` 桥接脚本自动读取 `x64`（端口 `9094`）和 `x32`（端口 `9095`）插件配置中的本地令牌并转发，避免手工复制 Token。 |
| `frida` | `D:\Work\Tools\MCP\frida\Start-Frida-MCP.cmd` | 与命令行共用 `D:\Work\Tools\Frida\.venv`（含 `frida` 与 `frida-mcp`）。 |
| `playwright` | `D:\Work\Tools\MCP\playwright\Start-Playwright-MCP.cmd` | 复用独立隔离的 Chromium 运行环境。 |
| `edge` | `D:\Work\Tools\MCP\edge\Start-Edge-MCP.cmd` | Playwright MCP `--extension` 模式，配合 Edge 扩展接管当前标签页（按需启用）。 |
| `android` | `D:\Work\Tools\MCP\android\Start-Android-MCP.cmd` | 调用 `@mobilenext/mobile-mcp`（`--stdio`），绑定已验证的 `adb.exe` 控制授权测试设备或模拟器。 |
| `mysql` | `D:\Work\Tools\MCP\mysql\Start-MySQL-MCP.cmd` | 调用 `@benborla29/mcp-server-mysql` 连接本地只读实例（默认强制 `ALLOW_INSERT/UPDATE/DELETE_OPERATION=false`）。 |
| *(可选)* `intellij-idea` | IDE 内置：`Settings -> Tools -> MCP Server` | IntelliJ IDEA 2026.2+ 内置官方 MCP Server。 |

### 2. 常见客户端配置文件位置（使用环境变量占位）

| 客户端软件 | 配置文件路径 | 格式说明 |
|---|---|---|
| **Antigravity** | `%USERPROFILE%\.gemini\config\mcp_config.json` | 标准 `{"mcpServers": { ... }}` JSON |
| **Codex** | `%USERPROFILE%\.codex\config.toml` | `[mcp_servers.<name>]` TOML 块 |
| **VS Code (Copilot / Agent)** | `%APPDATA%\Code\User\mcp.json` | VS Code `{"servers": { ... }}` JSON |
| **Claude Desktop / Cursor / Windsurf 等** | 各软件对应配置目录 | 标准 `{"mcpServers": { ... }}` JSON |

### 3. 通用 `mcpServers` JSON 配置模板

```json
{
  "mcpServers": {
    "reqable": {
      "command": "D:\\Work\\Tools\\MCP\\reqable\\Start-Reqable-MCP.cmd",
      "args": []
    },
    "jadx": {
      "command": "D:\\Work\\Tools\\MCP\\jadx\\Start-JADX-MCP.cmd",
      "args": []
    },
    "ghidra": {
      "command": "D:\\Work\\Tools\\MCP\\ghidra\\Start-Ghidra-MCP.cmd",
      "args": []
    },
    "x64dbg": {
      "command": "D:\\Work\\Tools\\MCP\\x64dbg\\Start-x64dbg-MCP.cmd",
      "args": []
    },
    "frida": {
      "command": "D:\\Work\\Tools\\MCP\\frida\\Start-Frida-MCP.cmd",
      "args": []
    },
    "playwright": {
      "command": "D:\\Work\\Tools\\MCP\\playwright\\Start-Playwright-MCP.cmd",
      "args": []
    },
    "android": {
      "command": "D:\\Work\\Tools\\MCP\\android\\Start-Android-MCP.cmd",
      "args": []
    },
    "mysql": {
      "command": "D:\\Work\\Tools\\MCP\\mysql\\Start-MySQL-MCP.cmd",
      "args": []
    },
    "edge": {
      "command": "D:\\Work\\Tools\\MCP\\edge\\Start-Edge-MCP.cmd",
      "args": []
    }
  }
}
```

---

## Agent Skills 登记（单一源 + 目录联接范式）

- **唯一源目录**：将本仓库中的 `inverx/` 放置于本地固定路径（示例：`<SkillsRoot>\inverx`），只维护这一份源码，所有客户端同步生效。
- `agents\openai.yaml` 与根目录 `openai.yaml` 保持一致（Windows 下可使用硬链接 `New-Item -ItemType HardLink` 维持同步）。
- Windows 下各客户端可通过 **Junction（目录联接，无需管理员权限）** 指向唯一源：

| 客户端 | Skills 目录（Junction 示例） | 备注 |
| :--- | :--- | :--- |
| Antigravity | `%USERPROFILE%\.gemini\config\skills\inverx` | 全局发现目录 |
| Codex（CLI / 桌面版） | `%USERPROFILE%\.codex\skills\inverx` | `$CODEX_HOME\skills` |
| Claude / OpenCode / Copilot 等兼容客户端 | `%USERPROFILE%\.claude\skills\inverx` | 兼容读取 `~/.claude/skills` |

登记命令示例（PowerShell）：

```powershell
New-Item -ItemType Junction -Path "<该软件skills目录>\inverx" -Target "<SkillsRoot>\inverx"
```

- 同一客户端若同时扫描多个目录，只保留一个 Junction，避免重复加载。
- 移除 Junction 请使用 `cmd /c rmdir "<Junction路径>"`，**不要**在资源管理器中直接递归删除，以免误删源目录内容。

---

## 无副作用验证命令模板（一键自检）

开始实际任务前，可按需运行对应启动器的只读自检命令（仅核对路径、哈希与版本，不打开 GUI）：

```powershell
# 便携工具与分析工具启动器自检示例
& 'D:\Work\Tools\VSCode\Start-VSCode.cmd' --verify
& 'D:\Work\Tools\Reverse\Ghidra\Start-Ghidra.cmd' --verify
& 'D:\Work\Tools\Reverse\DIE\Start-DIE.cmd' --verify
& 'D:\Work\Tools\Reverse\x64dbg\Start-x64dbg.cmd' --verify
& 'D:\Work\Tools\Reverse\JADX\Start-JADX.cmd' --verify
& 'D:\Work\Tools\Reverse\JADX\JADX-CLI.cmd' --verify
& 'D:\Work\Tools\Android\Apktool\Apktool.cmd' --verify

# 统一 MCP 启动入口自检示例
& 'D:\Work\Tools\MCP\reqable\Start-Reqable-MCP.cmd' --verify
& 'D:\Work\Tools\MCP\jadx\Start-JADX-MCP.cmd' --verify
& 'D:\Work\Tools\MCP\ghidra\Start-Ghidra-MCP.cmd' --verify
& 'D:\Work\Tools\MCP\x64dbg\Start-x64dbg-MCP.cmd' --verify
& 'D:\Work\Tools\MCP\frida\Start-Frida-MCP.cmd' --verify
& 'D:\Work\Tools\MCP\playwright\Start-Playwright-MCP.cmd' --verify
& 'D:\Work\Tools\MCP\android\Start-Android-MCP.cmd' --verify
& 'D:\Work\Tools\MCP\mysql\Start-MySQL-MCP.cmd' --verify
& 'D:\Work\Tools\MCP\edge\Start-Edge-MCP.cmd' --verify
```
