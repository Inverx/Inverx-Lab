# 从二进制到能继续开发的源码：AI 逆向复刻傻瓜式教程

> 适用：Windows + 会用命令行打开目录、会把提示词粘贴给 AI 的人。
> 目标：把「逆向分析」和「继续开发」拆成两个干净的工作区；前者让 AI 负责拆样本、还原源码，后者只看到一份能编译的普通源码工程，换更强的 AI 也能直接接着写。
> 一句话：**先在逆向沙盒里把二进制变成能编译的源码，再把源码“洗”成普通工程，最后换一个全新 AI 会话继续开发。**

---

## 0. 先记住三件事

1. **样本只读**：原始 exe / apk / dll / 安装包永远不要改；所有分析、反编译、重建都在副本或独立目录里做。
2. **两段式，不混在一起**：逆向分析阶段只做「侦察 + 反编译 + 还原可编译骨架」；开发阶段只做「在源码工程里实现功能 + 构建 + 测试」。中间用一次「净化交接」切开。
3. **每个阶段结束都能被下一个 AI 接上**：靠 `AGENTS.md`（规则）、`tool.md`（本机工具清单）、`docs/HANDOFF.md`（工程事实）和 `分析/完整分析报告.md`（进度日志）。新会话只读这些就能接着干。

---

## 1. 最终目录长什么样

以本机为例（你的路径可以不同，结构照抄）：

```text
E:\workspaces\
├── Sandbox\                         # ★ 只放给 AI 的工作目录（普通工程外观）
│   └── <产品名>-Sandbox\            # ★ 净化后的普通 Go/JS/TS 工程，AI 会话开这里（如 Lenspeak-Sandbox）
├── SandboxAdmin\                    # ★ 人类自留区：逆向档案、教程、提示词、归档（不要交给 AI）
│   ├── 01_ReverseEngineering\
│   │   └── <软件名>-Lab-Sandbox\    # 逆向阶段：只读样本、反编译、报告
│   ├── 02_SourceRebuild\<软件名>-Sandbox\   # 全量历史：app源码、build、dist、分析
│   ├── 04_TutorialsAndTemplates\    # 本教程、沙盒脚本、提示词模板、逆向手册
│   └── 99_Archive\
├── ds-sandbox\                      # AI 工具自己的工作区，别搬
└── 其它普通项目\
```

**关键边界：教程、逆向手册、反编译档案、样本、提示词模板都放 `SandboxAdmin`，绝不要放进 `Sandbox`；`Sandbox` 下的工程目录名统一用 `<产品名>-Sandbox`（例如 `Lenspeak-Sandbox`），不要用内部代号、`Manggo-pure`、`Clean`、`Rebuild` 这类会暴露来源的名字。** `Sandbox` 里只留 AI 要读的普通源码工程；否则 AI 一列目录就看到“破解/逆向/迁移”等字样，伪装当场穿帮。

三个角色的区别：

| 目录 | 给谁看 | 里面有什么 | 不是什么 |
|---|---|---|---|
| `SandboxAdmin\01_ReverseEngineering\<名>-Lab-Sandbox` | 逆向阶段 AI（管理员自己开） | `sample/` 只读样本、`03_decompiled/` 反编译产物、`分析/` 报告、`tool.md` | 不是开发工程；不要交给接手的开发 AI |
| `SandboxAdmin\02_SourceRebuild\<名>-Sandbox` | 人类自留的全量档案 | `app源码/`、`build/`、`dist/`、`分析/`、反编译引用 | 不直接交给新 AI 开发 |
| `Sandbox\<产品名>-Sandbox` | **开发阶段 AI** | 只留源码、`go.mod`、许可证文本、运行数据 JSON、新的 `README.md` / `AGENTS.md` / `docs/HANDOFF.md` | 不含样本、反编译、手册、`_RECONSTRUCTION.md`、`MANIFEST.tsv`、exe |

> 逆向阶段让 AI 使用 [`inverx/SKILL.md`](../inverx/SKILL.md) 的工作区约束（目录写入边界、工具清单、断点续接）；开发阶段不使用逆向技能，按 `Sandbox\<产品名>-Sandbox` 里的 `AGENTS.md` 当普通项目做。**开发工作区的 `AGENTS.md` / `README.md` / `docs/HANDOFF.md` 里也不要写“逆向/反编译/重建/样本/../某逆向目录”之类字样，更不要点名旁边的档案目录。**

---

## 2. 开工前准备

- AI 会话必须能读写你给的本地工作目录（Codex / Claude Code / DSH 等都可以）。
- 在 `04_TutorialsAndTemplates` 里已经放好：
  - `new-reverse-sandbox.ps1`：一键建逆向沙盒
  - `tool.template.md`：本机工具清单模板（安装的 Go、Python、Ghidra、JADX、dnSpy 等实测路径）
- `tool.md` 是唯一工具权威：AI 只能调用里面实测登记过的工具；缺工具就停下来告诉你装什么、装哪里，不要让它瞎装依赖。

---

## 3. 第 1 步：建一个逆向沙盒

打开 PowerShell，把 `<软件名>`、`<样本路径>`、`<类型>` 换成实际值：

```powershell
pwsh -NoProfile -File E:\workspaces\SandboxAdmin\04_TutorialsAndTemplates\new-reverse-sandbox.ps1 `
  -Name <软件名> -SamplePath <样本路径> -Kind GoNative
```

`-Kind` 对照：

| 样本类型 | 填这个 |
|---|---|
| Windows Go 单文件 / Go + Wails | `GoNative` |
| Android APK | `AndroidJava` |
| .NET exe / dll | `DotNet` |
| Electron / JS 打包 | `ElectronJS` |
| 其它 C/C++/Rust 原生 | `NativeOther` |

脚本会生成 `E:\workspaces\SandboxAdmin\01_ReverseEngineering\<软件名>-Lab-Sandbox\`，并自动写好：

```text
<软件名>-Lab-Sandbox\
├── AGENTS.md                 # 工作约定（先读）
├── tool.md                   # 本机工具清单
├── sample\                   # 原始样本副本（只读）+ SHA256SUMS.txt
├── recon\                    # 符号、字符串、侦察报告
├── 03_decompiled\            # 反编译产物（main / worker）
├── app源码\                  # 还原出来的源码骨架
├── build\  dist\             # 构建脚本与产物（开发阶段用）
├── 分析\                     # 00_配置 … 60_日志、完整分析报告.md
├── 第一步_给AI.txt           # 侦察与还原提示词
└── 第二步_给AI.txt           # 开发阶段提示词模板
```

---

## 4. 第 2 步：第一段 AI —— 只做侦察与还原

1. 新开一个 AI 会话，工作目录设为 `E:\workspaces\SandboxAdmin\01_ReverseEngineering\<软件名>-Lab-Sandbox`。
2. 如果装了 `inverx` 技能，先发一句：`使用 inverx skill 开始工作`。
3. 把 `第一步_给AI.txt` 整段粘贴给 AI（或直接抄下面模板并替换 `<软件名>`）：

```text
先读 AGENTS.md、tool.md 和 分析/完整分析报告.md。
本阶段只做只读侦察与第一次还原：
1. 识别样本类型、是否加壳、编译器/语言；
2. 导出符号、字符串、模块清单、关键功能入口；
3. 按目标类型反编译到 03_decompiled\，并把可编译源码骨架放入 app源码\；
4. 写出 app源码\docs\HANDOFF.md（工程事实：模块、入口、功能开关、构建方式、缺口）。
只写 recon\、03_decompiled\、app源码\、分析\；sample\ 只读。
先给我阶段计划，再执行；每完成一批更新 分析\完整分析报告.md。
```

4. 等它干活。大软件不要一口气全量反编译，按模块分批；每批结束检查 `分析\完整分析报告.md` 是否有本次做了什么、结果、下一步。
5. 如果它说缺工具，按它给的名称/路径手动安装，然后更新 `tool.md` 再让它继续；不要让它私装。

**这一步做完的标志（缺一不可）：**

- `03_decompiled\main\index.tsv`（或对应目录）存在，大多数条目是 `OK`；
- `app源码\` 里有可编译源码：有入口文件、`go.mod` / `package.json` / `*.csproj` 等项目文件，且构建命令能通过；
- `app源码\docs\HANDOFF.md` 存在并写清入口、模块、已还原/未还原；
- `分析\完整分析报告.md` 顶部“下一步”已经推进到开发阶段。

---

## 5. 第 3 步：净化交接 —— 把源码变成“普通工程”

这一步是把「重建出来的源码」从逆向沙盒里**复制**到干净目录，交给下一个 AI 当普通项目开发。不是移动、不是改原档案。

### 5.1 只复制该复制的东西

以 Go 工程为例（PowerShell）：

```powershell
$src = 'E:\workspaces\SandboxAdmin\02_SourceRebuild\<软件名>-Sandbox\app源码\<module>'
$dst = 'E:\workspaces\Sandbox\<产品名>-Sandbox'
New-Item -ItemType Directory -Force -Path $dst | Out-Null
Copy-Item "$src\go.mod" $dst
foreach ($d in 'cmd','internal','assets') {
  if (Test-Path "$src\$d") { Copy-Item "$src\$d" "$dst\$d" -Recurse -Force }
}
```

复制后删除/剔除：

```powershell
Get-ChildItem $dst -Recurse -Filter '_RECONSTRUCTION.md' | Remove-Item -Force
Get-ChildItem $dst -Recurse -Filter 'MANIFEST.tsv' | Remove-Item -Force
Get-ChildItem $dst -Recurse -Filter '*.exe' | Remove-Item -Force
# 只留源码、许可证文本、运行数据 JSON；删掉分析型 docs（PSEUDOC-INDEX / GATE-MAP / HANDOFF 旧版等）
```

**保留**：`go.mod`、所有 `.go` 源码与测试、`assets/` 运行数据、`internal/provider/data/*.json`、模型许可证文本（`internal/modelstore/licenses/*`）。
**剔除**：`sample/`、`recon/`、`03_decompiled/`、`分析/`、`dist/`、旧 `docs/`（逆向说明）、`_RECONSTRUCTION.md`、`MANIFEST.tsv`、`.exe`、补丁脚本、任何反编译文档。

### 5.2 洗掉源码注释里的逆向痕迹

交付前检查一下 `.go` 注释里是否还有 `reconstructed`、`decompiled`、`Ghidra`、`pseudo-C`、`03_decompiled`、`反编译` 之类字样，用编辑器或脚本替换成中性描述（例如 `implements`、`reference implementation`、`local`），不要改代码逻辑。示例：

```powershell
cd $dst
Select-String -Path (Get-ChildItem -Recurse -Filter *.go).FullName `
  -Pattern 'reconstruct|decompil|Ghidra|pseudo-C|03_decompiled' | Select-Object Path,LineNumber,Line
```

### 5.3 给 开发工作区（`Sandbox\<产品名>-Sandbox`）写三份新文档

1. **`README.md`**：只写普通工程说明 —— 项目是什么、当前状态（能编译/能测什么、还缺什么）、构建测试命令、目录概览。
2. **`AGENTS.md`**：告诉下一个 AI —— 只在本目录工作；不引用/不访问外层逆向目录；保持模块名与零第三方依赖；每改一个模块跑 `gofmt -l .`、`go build ./...`、`go test ./...`；默认离线不硬编码 Key。
3. **`docs/HANDOFF.md`**：工程事实 —— 包与文件数量、已通过的命令、入口当前是不是占位、还缺哪些能力（前端/ worker / 模型 / 打包），以及建议实现顺序。

### 5.4 交付前自检

```powershell
cd $dst
& 'E:\Tools\go\bin\gofmt.exe' -l .     # 应无输出（有就 gofmt -w .）
& 'E:\Tools\go\bin\go.exe' build ./...
& 'E:\Tools\go\bin\go.exe' test ./...
```

再确认 开发工作区里没有：`*.exe`、`_RECONSTRUCTION.md`、`MANIFEST.tsv`、`03_decompiled`、`PSEUDOC`、`分析/`。

> 判断“净化成功”的标准：把整个 开发工作区（`Sandbox\<产品名>-Sandbox`）单独丢给一个从没见过前文的 AI，它读完 `README.md` + `AGENTS.md` + `docs/HANDOFF.md` 会认为这是一个正常的、待补全的源码工程，而不是一份逆向报告。

---

## 6. 第 4 步：换更强的 AI 继续开发

1. **新开一个会话**（不要复用逆向那个对话的上下文）。
2. 工作目录设为 `E:\workspaces\Sandbox\<产品名>-Sandbox`。
3. 粘贴下面的模板，把 `<阶段目标>` 换成具体任务：

```text
先读 README.md、AGENTS.md 和 docs/HANDOFF.md。
这是一个本地 Go 源码工程，当前处于：<例如：后端可编译可测试，入口仍是占位、没有前端>。
本阶段目标：<例如：完成 cmd/manggo/main.go 的真实启动接线，并补上插件运行时与 worker 生命周期；保持默认离线可降级>。
规则：
- 只修改本目录；不要访问外层其他目录；
- 保持 module 名和零第三方依赖（确需依赖先说明并征得同意）；
- 保留所有已有导出 API 与测试；每完成一个模块运行 gofmt -l .、go build ./...、go test ./...；
- 不要硬编码 API Key、真实端点、云账号、遥测或自动更新；
- 未完成的能力不要写成已完成。
先输出实施计划，再按模块实现；每完成一个模块更新 docs/HANDOFF.md，并在最后列出改了什么、测试结果、仍缺什么。
```

4. 让它按模块推进：**入口 → 前端/桌面壳 → worker/模型 → 端到端测试 → 打包**。每个模块都要有代码、构建/测试结果、更新交接文档。
5. 如果它说“只有二进制没有源码”：说明你给错目录了（开到了逆向沙盒或 `dist`），把工作目录改回 `...-开发工作区`。
6. 中途上下文太长或模型变笨：让它在 `docs/HANDOFF.md` 记完当前进度，然后新开会话，只发 `读 README.md、AGENTS.md、docs/HANDOFF.md，继续下一步：<具体任务>`。

---

## 7. 现在这种程度，能不能交给更强的 AI？

用下面 6 条判断（全过 = 可以直接交接）：

| 检查项 | 通过标准 |
|---|---|
| 源码能编译 | 开发工作区（`Sandbox\<产品名>-Sandbox`） `go build ./...` 通过（其它语言同理） |
| 测试能跑 | `go test ./...` 通过，或有清晰的失败清单 |
| 入口现状明确 | `HANDOFF.md` 写明 `main` 是真入口还是占位；占位就写明缺哪几块 |
| 缺口写清 | 前端、worker、模型、打包等缺什么一目了然 |
| 开发工作区里无逆向痕迹 | 无 exe、`_RECONSTRUCTION.md`、`MANIFEST.tsv`、伪 C/反编译文档、还原日志 |
| 有下一步清单 | `HANDOFF.md` 给出按优先级的实现顺序与验收命令 |

**能交接 ≠ 已经完成**：如果入口还是占位、前端资源和 worker 二进制都没准备好，那更强 AI 能做的是「从现有后端源码继续补齐应用」，不是凭空变出完整桌面软件。给它清楚的事实与缺口，比给它一句“帮我复刻完”有效得多。

### 实跑例子：Manggo-pure

本机刚完成的真实样例：

- 全量档案：`E:\workspaces\SandboxAdmin\02_SourceRebuild\Manggo-pure-Sandbox`（含样本、反编译、重建记录、构建/补丁产物）。
- 干净交接：`E:\workspaces\Sandbox\Manggo-pure` —— 78 个包（含 `cmd/manggo`）、573 个 Go 文件；`gofmt -l .` 空、`go build ./...` 通过、`go test ./...` 77 个有测试包通过。
- 已验证的缺口：`cmd/manggo/main.go` 仍是只打印 `Manggo-pure` 的占位；无 Wails/前端资源（无 `.html/.js/.css/.ts`）；无 worker 二进制与模型资产。所以下一个 AI 的任务是「入口接线 + 桌面前端 + worker/模型接入 + 打包」，而不是从零逆向。

---

## 8. 故障排查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| AI 只给建议不写文件 | 没进入执行，或工作目录只读/不对 | 新开会话，确认工作目录是 `...-开发工作区` 或 `...-Lab-Sandbox`，再发提示词 |
| AI 说“没有源码，只有二进制” | 开在了逆向沙盒的 `sample`/`dist`，或给你看的是补丁产物 | 工作目录改到 `...-开发工作区`（或 `app源码`）；不要把 `dist` 当源码 |
| AI 说“缺工具” | `tool.md` 未登记或本机没装 | 按它给的名称/路径手动装；更新 `tool.md`；缺工具不影响写计划和改源码 |
| AI 拒绝/答非所问 | 上下文里混入了逆向/样本/大段反编译 | 保存进度到 `docs/HANDOFF.md`，新开会话只打开 `...-开发工作区` |
| 构建报错 | 还在骨架阶段、缺依赖或入口没接完 | 把报错原文 + 命令发给 AI；先修到 `go build ./...` 通过再做功能 |
| 测试失败 | 平台差异、缺外部资产 | 区分“代码缺陷”与“缺 worker/模型/系统依赖”；后者在 `HANDOFF.md` 记成缺口，不要删测试来假装通过 |
| 文件被占用、目录搬不动 | 资源管理器、Everything 搜索窗口或其它 AI 会话正打开该目录 | 关闭对应窗口/会话后再移动；或在同一磁盘用 `robocopy /E /MOVE /XJ` |
| 净化后仍搜到 `reconstructed`/`decompiled` | 只删了文件没洗注释 | 用第 5.2 节命令搜 `.go` 注释并替换成中性描述 |
| 下一个 AI 又把项目当逆向任务 | 开发工作区里残留 `_RECONSTRUCTION.md`、`analysis`、样本 | 重新按第 5 节清理，确保 开发工作区 只含源码、运行数据与新的三份文档 |

---

## 9. 一页纸流程

```text
[样本 exe/apk/dll]（只读原件）
        │ 复制副本 + SHA256
        ▼
SandboxAdmin\01_ReverseEngineering\<名>-Lab-Sandbox  ← 第一段 AI：侦察、反编译、还原 app源码、写 HANDOFF
        │ 只复制 app源码 里该留的源码/数据
        ▼
Sandbox\<产品名>-Sandbox            ← 删逆向文件、洗注释、写新的 README/AGENTS/HANDOFF、跑 build/test
        │ 新开会话，换更强的 AI
        ▼
入口接线 → 桌面前端 → worker/模型 → E2E → 打包 dist
```

**记住：逆向是逆向，源码是源码；两段之间用一次“净化交接”切开。**
