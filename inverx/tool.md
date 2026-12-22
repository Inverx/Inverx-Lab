# 当前电脑工具、运行环境与 MCP 登记规范

> **最后核对：2026-12-04（当前系统用户：`HASEE`）。** 本文件记录当前电脑已验证的工具、D 盘目录规范、专用启动器以及 **软件 + MCP 一体化接入方案**。

## 先遵守这些规则

1. 在安装、启动或配置本机工具前，先读完本文档并核对目标路径。
2. 用户希望 C 盘尽量保持干净：
   - 应用与运行时优先放在 `D:\Apps`（避免 `D:\Program Files` 被 Windows Store `TrustedInstaller` 权限锁死，同时确保 IDE 内置补丁更新无需管理员权限即可正常运行）；
   - 已安装在 D 盘根目录的独立软件（如 `D:\Microsoft VS Code`、`D:\Reqable`、`D:\Weixin`、`D:\leidian`）原地保留；
   - 便携工具、专用启动脚本、稳定配置和 MCP 公共入口放在 `D:\Work\Tools`；
   - 应用缓存和临时文件统一放在 `D:\temp`；
   - 代码与项目放在 `D:\Work`。
3. 不要为了清理 C 盘而全局篡改系统或用户的 `USERPROFILE`、`APPDATA`、`LOCALAPPDATA`、`TEMP` 或 `TMP`。优先使用每个工具的专用启动脚本和工具专属环境变量。
4. 不要自动删除用户下载的安装包、压缩包、样本或工具目录（安装包统一保存在 `D:\Download`）。
5. 工具或 MCP 服务变更后，只有在**路径、版本或 `--verify` 启动脚本、数据目录**均验证通过后，才更新本文档。

## 目录约定

| 用途 | 路径 | 说明 |
|---|---|---|
| 代码和项目 | `D:\Work\<project>` | 每个实际任务一个目录。 |
| 本机整理与说明 | `D:\Work\Computer` | 本文件副本、可选备份目录、安装与收尾脚本（`install-scripts\`）。 |
| 安装版软件与运行时 | `D:\Apps` 及其下级安装目录 | JDK、Python、Node.js、Git、IDEA、Android Studio、MySQL、Navicat、Firefox、Clash Verge。 |
| 便携工具与专用配置 | `D:\Work\Tools` | 便携工具、专用启动脚本、稳定配置。 |
| MCP 统一启动入口 | `D:\Work\Tools\MCP` | 供 Antigravity、Codex、VS Code 及未来其他 Agent 软件共用的 MCP 入口与配置模板。 |
| 通用缓存和临时文件 | `D:\temp` | 应用缓存、包缓存和工具临时文件。 |
| 安装包归档 | `D:\Download` | 官方安装包、MSI、ZIP 与插件归档。 |
| 微信聊天文件目录 | `D:\WeChatFiles` | 微信存储空间迁移目标目录。 |

---

## 已验证的基础环境与软件清单

| 工具 | 已验证版本 | 程序或日常入口 | MCP 能力（Agent 调用方式） |
|---|---:|---|---|
| Temurin JDK | 21.0.13+9 LTS | `D:\Apps\Eclipse Adoptium\jdk-21.0.13.9-hotspot\bin\java.exe` | 基础运行时（`JAVA_HOME` 已固定指向此处） |
| Python | 3.14.10 | `D:\Apps\Python314\python.exe` | 基础运行时（`PIP_CACHE_DIR=D:\temp\pip`，`PYTHONPYCACHEPREFIX=D:\temp\python-pycache`） |
| uv | 0.13.7 | `D:\Work\Tools\uv\uv.exe` / `uvx.exe` | Python 工具与 MCP 运行器（缓存位于 `D:\temp\uv\cache`） |
| Node.js / npm | Node 26.13.0 LTS / npm 11.20.0 | `D:\Apps\nodejs\node.exe` / `npm.cmd` | 全局包位于 `D:\Work\Tools\Node\npm-global`，缓存位于 `D:\temp\npm` |
| Git | 2.56.0.windows.4 | `D:\Apps\Git\cmd\git.exe` | Agent 直接调用 `git` CLI |
| Visual Studio Code | 1.145.0 | `D:\Work\Tools\VSCode\Start-VSCode.cmd`（程序：`D:\Microsoft VS Code\Code.exe`） | 作为 MCP 客户端已登记全套 MCP 服务 |
| DeepSeek Harness | 0.2.2（应用 ProductVersion；内部安装目录版本 `44.7.0`） | `D:\Apps\deepseek\DeepSeek Harness.exe` | 当前工作环境；内置 Node 24.21.0、pnpm 11.28.5 |
| Reqable | 3.3.10 | `D:\Reqable\Reqable.exe` | **自带 `mcp-server.exe`** → `D:\Work\Tools\MCP\reqable\Start-Reqable-MCP.cmd` |
| JADX (GUI + CLI) | 1.5.6 | GUI：`D:\Work\Tools\Reverse\JADX\Start-JADX.cmd`<br>CLI：`D:\Work\Tools\Reverse\JADX\JADX-CLI.cmd` | **已装 `jadx-ai-mcp` 6.5.0 插件** → `D:\Work\Tools\MCP\jadx\Start-JADX-MCP.cmd` |
| Ghidra | 12.1.3 PUBLIC | `D:\Work\Tools\Reverse\Ghidra\Start-Ghidra.cmd` | **已装 `GhidraMCP` 7.0.0 扩展（205 工具）** → `D:\Work\Tools\MCP\ghidra\Start-Ghidra-MCP.cmd` |
| x64dbg | 2026.05.27 | `D:\Work\Tools\Reverse\x64dbg\Start-x64dbg.cmd` | **已装 `x64dbg-MCP-Server` 1.7 原生插件** → `D:\Work\Tools\MCP\x64dbg\Start-x64dbg-MCP.cmd` |
| Detect It Easy (DIE) | 3.21 | `D:\Work\Tools\Reverse\DIE\Start-DIE.cmd` | Agent 直接调用命令行 / GUI |
| Frida + frida-tools | 17.25.2 / 14.11.0 | `D:\Work\Tools\Frida\.venv\Scripts\frida.exe`（已加入用户 `PATH`） | **同环境内置 `frida-mcp` 0.1.1** → `D:\Work\Tools\MCP\frida\Start-Frida-MCP.cmd` |
| Apktool | 3.0.3 | `D:\Work\Tools\Android\Apktool\Apktool.cmd` | Agent 直接调用命令行包装器 |
| Android SDK / ADB | Platform Tools 37.0.1 / Build Tools 36.0.0 | `D:\Work\Tools\Android\bin\adb.cmd`（已加入用户 `PATH`） | **已装 `@mobilenext/mobile-mcp`** → `D:\Work\Tools\MCP\android\Start-Android-MCP.cmd` |
| scrcpy | 4.1 | `D:\Work\Tools\Android\Scrcpy\Start-Scrcpy.cmd`（CLI：`scrcpy`） | 复用 SDK ADB 37.0.1 |
| Escrcpy | 3.2.0 | `D:\Work\Tools\Android\Escrcpy\Start-Escrcpy.cmd`（CLI：`escrcpy`） | 复用 SDK ADB 37.0.1 与 scrcpy 4.1 |
| Apache Maven | 3.9.16 | `D:\Work\Tools\Maven\bin\mvn.cmd`（CLI：`mvn`） | Agent 直接调用 `mvn` CLI |
| Gradle | 8.11.1 | `D:\Work\Tools\Gradle\gradle-8.11.1\bin\gradle.bat`（CLI：`gradle`） | 使用 Temurin JDK 21.0.13；Agent 直接调用 Gradle CLI |
| IntelliJ IDEA | 2026.2.2 | `D:\Work\Tools\JetBrains\IntelliJ IDEA\Start-IntelliJ-IDEA.cmd`（程序：`D:\Apps\JetBrains\IntelliJ IDEA 2026.2.2`） | **IDE 内置 MCP Server**（`Settings -> Tools -> MCP Server` 开启） |
| PyCharm | 2026.3（Build 263.7307.206） | `D:\Apps\PyCharm 2026.3\bin\pycharm64.exe` | JetBrains Python IDE；未登记独立 MCP 入口 |
| Android Studio | Quail 4 \| 2026.1.4（Build AI-261.26222.65.2614.16379836） | `D:\Work\Tools\Android\Android Studio\Start-Android-Studio.cmd`（程序：`D:\Apps\Android\Android Studio`） | 配合 `android` MCP 与 Gradle / ADB CLI |
| MySQL Community Server | 8.4.13 LTS | `D:\Work\Tools\MySQL\Open-MySQL-Console.cmd`（程序：`D:\Apps\MySQL\MySQL Server 8.4`，数据：`D:\MySQL\Data`） | **已装 `@benborla29/mcp-server-mysql`（默认只读）** → `D:\Work\Tools\MCP\mysql\Start-MySQL-MCP.cmd` |
| Navicat Premium | 17.3 | `D:\Work\Tools\Navicat Premium\17\Start-Navicat-Premium.cmd`（程序：`D:\Apps\PremiumSoft\Navicat Premium 17`） | 供人工 GUI 管理数据库；Agent 走上方 `mysql` MCP |
| Playwright MCP | 0.0.80 | `D:\Work\Tools\MCP\playwright\Start-Playwright-MCP.cmd` | 独立 D 盘 Chromium 有头隔离浏览器 MCP |
| OpenCodex | 2.78.0 | `D:\Work\Tools\OpenCodex\Start-OpenCodex.cmd` | 本地 Codex 路由代理工具 |
| 7-Zip | 26.05 | `D:\Work\Tools\7zip\7z.exe` | 便携命令行解压工具 |
| Mozilla Firefox | 159.0.1 zh-CN | `D:\Apps\Mozilla Firefox\firefox.exe` | 已迁移至 D 盘 |
| Clash Verge | 2.5.10 | `D:\Apps\Clash Verge\clash-verge.exe` | 已验证程序入口；未登记当前配置备份路径 |

## 可选工作应用

| 应用 | 已验证版本 | 程序入口 | MCP 能力（Agent 调用方式） |
|---|---:|---|---|
| AskLink Launcher | 4.4.1.0 | `D:\Apps\AskLink\AskLinkLauncher.exe` | 未登记独立 MCP 入口 |
| CC Switch | 4.0.32 | `D:\Apps\CCswitch\cc-switch.exe` | 未登记独立 MCP 入口 |
| Cockpit Tools | 1.3.83 | `D:\Apps\Cockpit Tools\cockpit-tools.exe` | 未登记独立 MCP 入口 |

---

## MCP 服务与多 Agent 客户端接入指南（统一维护）

所有 MCP 服务均已在 `D:\Work\Tools\MCP\<服务名>\Start-*-MCP.cmd` 封装了**零控制台噪音、缓存与临时文件强制落 D 盘**的标准 `stdio` 启动脚本。任何支持 MCP 的 Agent 软件只需指向这 9 个脚本即可，**无需重复安装软件或单独配置环境变量**。

### 1. 本机 9 个统一 MCP 启动入口说明

| MCP 名称 | 统一启动脚本 (`command`) | 工作方式与前置条件 |
|---|---|---|
| `reqable` | `D:\Work\Tools\MCP\reqable\Start-Reqable-MCP.cmd` | 直接调用 `D:\Reqable\mcp-server.exe --scope all`。使用抓包控制功能时先打开 Reqable。 |
| `jadx` | `D:\Work\Tools\MCP\jadx\Start-JADX-MCP.cmd` | 连接 `Start-JADX.cmd` 中已安装的 `jadx-ai-mcp` 插件（默认监听 `http://127.0.0.1:8650`）。分析 APK 时先用桌面 **JADX** 打开目标文件。 |
| `ghidra` | `D:\Work\Tools\MCP\ghidra\Start-Ghidra-MCP.cmd` | 调用 `bridge-mcp-ghidra.exe` 连接 Ghidra 12.1.3 的 `GhidraMCP` 7.0.0 插件（`http://127.0.0.1:8080/`）。首次在 Ghidra CodeBrowser 中勾选 `File -> Configure -> Developer/Miscellaneous -> GhidraMCPPlugin` 即可自动监听。 |
| `x64dbg` | `D:\Work\Tools\MCP\x64dbg\Start-x64dbg-MCP.cmd` | 通过 `x64dbg_stdio_bridge.py` 自动读取 `D:\Work\Tools\Reverse\x64dbg\release\x64\mcp_config.json`（端口 `9094`）和 `x32\mcp_config.json`（端口 `9095`）中的 `AuthToken`，将 `stdio` 转发给原生插件 `x64dbg-MCP-Server.dp64/.dp32`，**无需人工复制粘贴 Bearer Token**。 |
| `frida` | `D:\Work\Tools\MCP\frida\Start-Frida-MCP.cmd` | 与日常 `frida` 命令行共用 `D:\Work\Tools\Frida\.venv`（Frida 17.25.2 + `frida-mcp` 0.1.1）。Android 端 `frida-server-17.25.2-android-x86_64` 已解压在 `D:\Work\Tools\Frida\`。 |
| `playwright` | `D:\Work\Tools\MCP\playwright\Start-Playwright-MCP.cmd` | 复用 `D:\Work\Tools\BrowserMCP\Playwright` 下的 D 盘 Chromium，有头隔离运行。 |
| `edge` | `D:\Work\Tools\MCP\edge\Start-Edge-MCP.cmd` | **有头，直接接管你当前正在用的 Edge**（Playwright MCP `--extension` 模式，复用登录态，你和 Agent 同时操作同一浏览器）。前置：Edge 安装 *Playwright Extension*（`mmlmfjhmonkocbjadbfplnigmagldckm`）；首次连接在 Edge 弹窗中选择共享的标签页，可选 Token 文件免确认。详见 `D:\Work\Tools\BrowserMCP\PlaywrightEdge\README.md`。 |
| `android` | `D:\Work\Tools\MCP\android\Start-Android-MCP.cmd` | 调用 `@mobilenext/mobile-mcp`（`mcp-server-mobile.cmd --stdio`），自动绑定 `D:\Work\Tools\Android\Sdk\platform-tools\adb.exe` 控制雷电模拟器或真机。 |
| `mysql` | `D:\Work\Tools\MCP\mysql\Start-MySQL-MCP.cmd` | 调用 `@benborla29/mcp-server-mysql` 连接 `127.0.0.1:3306`，默认强制只读（`ALLOW_INSERT/UPDATE/DELETE_OPERATION=false`）。 |
| *(可选)* `intellij-idea` | IDE 内置：`Settings -> Tools -> MCP Server -> Enable MCP Server` | IntelliJ IDEA 2026.2+ 内置官方 MCP Server，可在该设置页一键勾选自动同步到客户端。 |

### 2. 已登记的 3 个客户端配置文件位置

| 客户端软件 | 配置文件路径 | 格式说明 |
|---|---|---|
| **Antigravity** | `C:\Users\HASEE\.gemini\config\mcp_config.json` | 标准 `{"mcpServers": { ... }}` JSON |
| **Codex** | `C:\Users\HASEE\.codex\config.toml` | `[mcp_servers.<name>]` TOML 块 |
| **VS Code (Copilot / Agent)** | `D:\Work\Tools\VSCode\user-data\User\mcp.json`<br>`C:\Users\HASEE\AppData\Roaming\Code\User\mcp.json` | VS Code `{"servers": { ... }}` JSON（专用启动器与默认入口已同步配置） |

### 3. 以后登记到其他 Agent 软件的通用模板

预置模板文件已保存在 `D:\Work\Tools\MCP\config-templates\`：
- `D:\Work\Tools\MCP\config-templates\mcpServers.json`：适用于 **Claude Desktop** (`%APPDATA%\Claude\claude_desktop_config.json`)、**Cursor** (`~/.cursor/mcp.json`)、**Windsurf** (`~/.codeium/windsurf/mcp_config.json`)、**Cline / Roo Code**、**OpenCode** 等所有采用标准 `mcpServers` 结构的客户端。
- `D:\Work\Tools\MCP\config-templates\vscode-mcp.json`：适用于 **VS Code** 及其衍生编辑器 (`mcp.json`)。
- `D:\Work\Tools\MCP\config-templates\codex-mcp.toml`：适用于 **Codex CLI / Desktop** (`~/.codex/config.toml`)。

标准 JSON 块（可直接复制到任何新 Agent 软件的 MCP 配置中）：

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

## Agent Skills 登记（单一源 + 目录联接）

- **唯一源目录**：`D:\Work\inverx`（`SKILL.md` + `references\` + `scripts\` + `agents\openai.yaml`）。只改这里，所有客户端立即生效。
- `agents\openai.yaml` 是根目录 `openai.yaml` 的**硬链接**（同一份数据，Codex 规范位置）；若编辑器保存后两者内容不一致，删除 `agents\openai.yaml` 后重新执行 `New-Item -ItemType HardLink -Path D:\Work\inverx\agents\openai.yaml -Target D:\Work\inverx\openai.yaml`。
- 各客户端通过 **Junction（目录联接，无需管理员）** 指向唯一源：

| 客户端 | Skills 目录（Junction） | 备注 |
| :--- | :--- | :--- |
| Antigravity | `C:\Users\HASEE\.gemini\config\skills\inverx` | 全局发现目录 |
| Codex（CLI / 桌面版） | `C:\Users\HASEE\.codex\skills\inverx` | `$CODEX_HOME\skills` |
| ZCode / OpenCode / VS Code Copilot / GitHub Copilot CLI | `C:\Users\HASEE\.claude\skills\inverx` | 这些客户端均兼容读取 `~/.claude/skills` |

- **登记到新的 Agent 软件**：找到该软件的个人 skills 目录（常见：`~/.agents/skills`、`~/.claude/skills`、`~/.copilot/skills`、`~/.config/opencode/skills`），执行：

```powershell
New-Item -ItemType Junction -Path "<该软件skills目录>\inverx" -Target "D:\Work\inverx"
```

- 同一客户端若同时扫描多个目录（例如 OpenCode 同时读 `~/.claude/skills` 与 `~/.agents/skills`），只放一个 Junction，避免重复加载。
- 删除 Junction 用 `cmd /c rmdir "<Junction路径>"`，**不要**用资源管理器递归删除，以免误删源目录内容。

---
## 无副作用验证命令（一键自检）

开始实际任务前，可按需运行以下任一验证命令（只检查路径、哈希与版本，不打开 GUI）：

```powershell
# 便携工具与 IDE / 数据库启动器自检
& 'D:\Work\Tools\VSCode\Start-VSCode.cmd' --verify
& 'D:\Work\Tools\JetBrains\IntelliJ IDEA\Verify-IntelliJ-IDEA.cmd'
& 'D:\Work\Tools\Android\Android Studio\Verify-Android-Studio.cmd'
& 'D:\Work\Tools\Android\Verify-Android-SDK.cmd'
& 'D:\Work\Tools\Android\Scrcpy\Verify-Scrcpy.cmd'
& 'D:\Work\Tools\Android\Escrcpy\Verify-Escrcpy.cmd'
& 'D:\Work\Tools\Maven\Verify-Maven.cmd'
& 'D:\Work\Tools\MySQL\Verify-MySQL.cmd'
& 'D:\Work\Tools\Navicat Premium\17\Verify-Navicat-Premium.cmd'
& 'D:\Work\Tools\OpenCodex\Start-OpenCodex.cmd' --verify
& 'D:\Work\Tools\BrowserMCP\Playwright\Verify-Playwright-MCP.cmd'
& 'D:\Work\Tools\BrowserMCP\PlaywrightEdge\Verify-Edge-MCP.cmd'
& 'D:\Work\Tools\Reverse\Ghidra\Start-Ghidra.cmd' --verify
& 'D:\Work\Tools\Reverse\DIE\Start-DIE.cmd' --verify
& 'D:\Work\Tools\Reverse\x64dbg\Start-x64dbg.cmd' --verify
& 'D:\Work\Tools\Reverse\JADX\Start-JADX.cmd' --verify
& 'D:\Work\Tools\Reverse\JADX\JADX-CLI.cmd' --verify
& 'D:\Work\Tools\Android\Apktool\Apktool.cmd' --verify

# 9 个统一 MCP 启动入口自检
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
