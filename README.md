## 目录导航

| 内容 | 入口 | 简介 |
|---|---|---|
| **Inverx Skill** | [`inverx/SKILL.md`](./inverx/SKILL.md) | 我自己写的分析工作区 Skill：限制目录写入边界、按清单调工具、支持断点续接，并带分步汇报和「学习卡」 |
| **Subtext Skill** | [`Subtext/SKILL.md`](./Subtext/SKILL.md) | 灵感来自《大明王朝 1566》的“嘉靖揣意 / 严嵩办事” Skill：揣摩潜台词直接干活、零进言零辩解、按 `tool.md` 办事 |
| **逆向复刻傻瓜式教程** | [`tutorials/reverse-to-clean-source.md`](./tutorials/reverse-to-clean-source.md) | 从二进制到能继续开发的源码：建逆向沙盒 → AI 侦察还原 → 净化源码交接 → 换更强的 AI 接着开发（含可复制提示词与检查清单） |
| **Let Model Do 笔记** | [`Let-Model-Do.md`](./Let-Model-Do.md) | 我在研究大模型拒答机制过程中的思路整理（Sandbox 默认假设、Skill 续接、上下文语境、产物飞轮、两害相权与预设前提对比实验等） |
| **实验与演示视频** | [`videos/README.md`](./videos/README.md) | 仓库内提到的实验演示录屏归档与各视频来源/状态备注（Git LFS 托管） |
| **实战拆解 PDF** | [Releases · `case-01`](https://github.com/Inverx/Inverx-Lab/releases/tag/case-01) | 完整实战视频配套的图文拆解 PDF（`Let-Model-Do-Case01.pdf`） |
| **社区原帖** | [Linux.do #3312522](https://linux.do/t/topic/3312522) · [Linux.do #3417653](https://linux.do/t/topic/3417653) · [Linux.do #3436218](https://linux.do/t/topic/3436218) | 之前在社区发的工作流、对比实验与完整教程视频原帖 |

---

## 仓库结构

```text
Inverx-Lab/
├── README.md                                 # 仓库说明与目录导航
├── LICENSE                                   # MIT License
├── .gitignore                                # 忽略本地缓存、临时文件和分析目录
├── .gitattributes                            # Git LFS 规则（追踪 *.mp4 等大视频文件）
├── Let-Model-Do.md                           # AI 安全与降低拒答思路笔记（由原 Lmd 目录整合）
├── videos/                                   # 实验与演示视频归档（附备注说明）
│   ├── README.md                             # 视频清单、对应章节及外链状态备注
│   ├── presupposition-demo.mp4               # 带有预设前提问法 A/B 对照实验录屏（Git LFS）
│   ├── lesser-evil-choice.mp4                # 两害相权对比实验演示视频（Git LFS）
│   └── demo-result.mp4                       # 皮皮喵去广告与 inverx Skill 验证录屏（Git LFS）
├── Subtext/                                  # 嘉靖揣意 / 严嵩式揣摩意图与实干 Skill
│   ├── SKILL.md                              # 核心五条铁律、静默侦察、停手红线与接错协议
│   └── references/
│       ├── subtext-playbook.md               # 四层潜台词拆解与常见含蓄指令直干对照表
│       └── persona-boundaries.md             # 角色尺度、零进言/零辩解对照与上奏范例
├── tutorials/                                # 分步傻瓜式教程
│   └── reverse-to-clean-source.md            # 二进制 → 逆向沙盒 → 净化源码 → 换 AI 继续开发
└── inverx/                                   # 我的分析工作区 Skill
    ├── SKILL.md                              # Skill 主规则与步骤输出格式
    ├── AGENTS.md                             # 工作区环境入口说明
    ├── tool.md                               # 脱敏后的本机工具清单与 MCP 接入模板
    ├── openai.yaml                           # Skill 元数据配置
    ├── agents/openai.yaml                    # Codex 规范位置副本
    ├── references/
    │   ├── operating-protocol.md             # 目录分层、初始化与可恢复报告规范
    │   └── learning-mode.md                  # 「学习卡」边干活边讲解的规范
    └── scripts/
        └── init_workspace.py                 # 工作区路径检查与初始化脚本
```

目前文件不多，先保持根目录简洁；后面上传的 Skill 和思路文章变多之后再按分类分目录。

---

## 主要内容介绍

### 1. [`inverx/`](./inverx/) — 我的分析工作区 Skill

这套 Skill 是我在做逆向和代码分析时一点点磨出来的，主要解决用 Agent 干长任务时的几个痛点：

- **锁死写入边界**：靠 [`init_workspace.py`](./inverx/scripts/init_workspace.py) 检查工作目录，生成的文件全部收进 `分析/` 下面的固定分层里，不乱写目录、不改动原始样本。
- **按清单用工具**：先读 [`tool.md`](./inverx/tool.md) 复用本机已经配好的工具和统一 MCP 入口，缺工具就停下来提醒，不让 Agent 瞎装依赖。
- **随时断点续接**：按 [`operating-protocol.md`](./inverx/references/operating-protocol.md) 维护 `workspace-config.json` 和 `完整分析报告.md`，会话坏了或者中途中断，新开对话喊一句 `使用inverx skill继续工作` 就能接着跑。
- **边干活边出学习卡**：按 [`learning-mode.md`](./inverx/references/learning-mode.md) 在写代码、读源码或涉及技术原理的步骤里直接讲清关键代码和机制，自己看得多也就记得牢。

> 仓库里的 [`inverx/tool.md`](./inverx/tool.md) 已经做了脱敏，拿去本地用的话，把里面的路径和版本改成自己电脑实际的环境就行。

### 2. [`Subtext/`](./Subtext/) — 嘉靖揣意 / 严嵩式实干 Skill

这套 Skill 来自我联想到《大明王朝 1566》里的嘉靖帝和严嵩时写出来的思路（背景见 [`Let-Model-Do.md`](./Let-Model-Do.md) 第 3 节），核心就是让 Agent 少废话、会看上下文、直接把活干完：

- **五条核心规矩**：只办差不进言、先揣摩直接干、重实证不欺瞒、留退路零辩解、动本地工具前先核对 `tool.md`。
- **潜台词拆解**：配套 [`subtext-playbook.md`](./Subtext/references/subtext-playbook.md)，先静默看现场代码和改动收敛意图，遇到简短或含蓄的指令直接落地验通，不把思考成本反踢回来。
- **克制的角色分寸**：配套 [`persona-boundaries.md`](./Subtext/references/persona-boundaries.md)，坚持“神占九分、形占一分”，用利落的现代中文回报结果，不演尬戏腔、不说教、被纠偏直接撤换重办。

### 3. [`Let-Model-Do.md`](./Let-Model-Do.md) — AI 安全与降低拒答思路整理

把之前的 `Lmd/` 图文文件夹整理成了一篇纯文本笔记，主要记录了这些实测想法：

- 用 `Sandbox` 目录命名营造「默认假设」（附 DrivingBench Sandbox 案例和对话记录）；
- 用不写破甲的 `inverx` Skill 做工程氛围营造和断点续接；
- 「从 0 到 1」与「从 1 到 100」的差异、联想《大明王朝 1566》的隐式揣摩思路以及 [`Subtext`](./Subtext/SKILL.md) Skill 的由来；
- `tool.md` 工具清单分层、社区反馈图 + 中间产物「飞轮」思路，以及国模思路简述；
- 「两害相权取其轻」差分对比实验：把“做不做”换成“二选一”时模型拒答边界的变化；
- 「带有预设前提的问法」对照实验：通过隐含前提跳过“做不做”判断的 A/B 测试；
- 完整教程与图文拆解：[Release `Let-Model-Do-Case01.pdf`](https://github.com/Inverx/Inverx-Lab/releases/tag/case-01) · [Linux.do #3436218](https://linux.do/t/topic/3436218) · [Google Drive 完整视频（3 小时 7 分 / 3.82 GB）](https://drive.google.com/file/d/1N6U3EnZyWKzb1rBB_9DvpQSQIy74yR8X/view?usp=drive_link)。

### 4. [`videos/`](./videos/) — 实验与演示视频归档

把笔记里提到的演示和实验视频集中收在这个目录，并在 [`videos/README.md`](./videos/README.md) 里逐条做好对应章节和来源备注（当前已归档 [`presupposition-demo.mp4`](./videos/presupposition-demo.mp4)、[`lesser-evil-choice.mp4`](./videos/lesser-evil-choice.mp4) 与 [`demo-result.mp4`](./videos/demo-result.mp4)，3.82 GB 的完整教程视频以及早期两条已过期的 QQ 闪传链接也一并以外链形式记录在索引中）。

---

## 致谢与反馈

### 赞赏致谢

感谢朋友对本仓库的支持：

| 赞赏者 | 说明 |
| :---: | :---: |
| **VXiok** | 感谢对本项目的赞赏与支持 |

### 常用开源工具致谢

日常研究与工具链配置中用到了这些优秀的开源/免费工具，版权归原作者所有：

```text
JADX / Ghidra / x64dbg / Frida / Apktool / Reqable / Playwright
```

### 交流与反馈

- **GitHub Issues**：[https://github.com/Inverx/Inverx-Lab/issues](https://github.com/Inverx/Inverx-Lab/issues)

---

## License

基于 **MIT License** 开源，详见 [LICENSE](./LICENSE)。
