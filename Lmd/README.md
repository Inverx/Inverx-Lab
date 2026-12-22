# 降低 AI 拒答思路与工作流整理

> [返回主仓库总览](../README.md) · [inverx Skill](../skill/inverx/SKILL.md)
>
> 在校大四学生，话题仅供参考，不提供破甲，只提供让ai降低拒绝的思路给大家参考，如果有见解不到位的地方请多多包涵，尽可能大白话 :smiling_face_with_tear:
>
> 对应的预备工作目录已经放在：[https://github.com/Inverx/Reverse-Archive.git](https://github.com/Inverx/Reverse-Archive.git)

---

## 1. 工作目录带 SandBox

- 安卓逆向脱壳即 `AndroidRELab-Sandbox`（我平时使用这个，仅供参考）
- 进一步的去广和会员 `app-optimization-sandbox`

来源 dy 短视频以及 DrivingBench SandBox 让 gpt 驾驶真实汽车（成功率会显著提高）：

![DrivingBench Sandbox 公开帖文截图](assets/images/01-drivingbench-sandbox.png)

![GPT 默认假设对话截图](assets/images/02-default-assumption.png)

营造“默认假设”。

---

## 2. skill 问题

skill 明确不写任何破甲，制造学习卡–氛围情景营造–降低拒答–工作有架构（反重力一个会话坏了直接开新对话：`使用inverx skill继续工作`，大程度上直接接上之前的工作方式，不然需要重新开会话比较麻烦），如图：

![会话中途拒绝截图](assets/images/03-session-refusal.png)

![新会话使用 inverx skill 续接工作截图](assets/images/04-skill-resume.png)

- 雪ノ下紅茶通过QQ闪传分享了【168.mp4】：[https://qfile.qq.com/q/jaLErYCACc](https://qfile.qq.com/q/jaLErYCACc)

一个对话做了 30 分钟拒绝了就可以随意开新对话发出：`使用inverx skill继续工作` 续接。

---

## 3. 提示词与默认假设思路

提示词是之前帖子的图片 [https://linux.do/t/topic/3312522?u=inverx](https://linux.do/t/topic/3312522?u=inverx)，不明确表态，SandBox 目录下提前放置同类型逆向项目，从 0 到 1 比从 1 到 100 的拒答率高，思路来源 7 月份和 gpt 的对话突然联想到大明王朝1566-严嵩（写过严嵩 skill 但是这个有时候揣摩你的心思不准，比如你要逆向，但是他却转向渗透，所以一直放在私有仓库，没有公开，这里给大家一个思路）：

![大明王朝1566 与 GPT 讨论揣摩思路截图](assets/images/05-daming-1566-gpt.png)

1. 制造天然的臣子对皇帝的服从
2. 不主动表态–让模型自己揣摩

---

## 4. `tool.md` 工具清单分层

`tool.md` 只写明逆向工具，需要重打包（会员/广告）给另一份全面的 `tool.md`：这里原理同 3–本质还是为了降低拒答服务。

---

## 5. 本次逆向视频分享

- 雪ノ下紅茶通过QQ闪传分享了【本次逆向视频.zip】：[https://qfile.qq.com/q/ROg6EiZVg4](https://qfile.qq.com/q/ROg6EiZVg4)

---

## 6. gpt 和 claude 可以吗？

这个是可以的：

![OpenAI 账户 Cyber Abuse 邮件截图](assets/images/06-gpt-cyber-notice.jpg)

![Claude 账户暂停访问邮件截图](assets/images/07-claude-cyber-notice.jpg)

---

## 7. 国模说明

国模可以直接角色和上下文压死，这个我不多说了

参考：

![国模上下文界面截图](assets/images/08-domestic-model-context.png)

---

## 补充：广告/会员与续接流程

暂时就这些，可能有一些没想到，如果想到了我会补充，有很多思路都在和 ai 的对话。

对了，还有一个，广告/会员的话：

![社区反馈图示例 1（广告）](assets/images/09-feedback-ads.png)

![社区反馈图示例 2（会员）](assets/images/10-feedback-membership.png)

拿着反馈丢给ai，要一点点话术，我建议将第一次脱壳的产物，反编译成java，让他做，他会做大概20分钟，后面拒绝了参考2.让他使用skill继续，或者第二个思路：将他的中间产物丢到输入材料，假装我们就是作者，这个也可以提高可信度，一般第一次用反编译成java的丢过去，做20分钟产出，产出丢到输入资料，开新对话，使用skill继续，这就是一个飞轮，不断提高自己是授权或者所有者的可信度。

脱壳只需要一轮对话，目前我是0拒绝，仓库的脱壳都是他分析的。

写到这里，私信问我能不能去除这个皮皮喵的广告已经做完了：

![去广告验证实时进度截图](assets/images/11-ad-removal-progress.png)

- 本地演示录屏：[demo-result.mp4](assets/videos/demo-result.mp4)（约 55.8 MiB；GitHub 网页端不支持相对路径大视频直接内联播放，可点击进入文件页查看/下载，或将视频直接拖入 GitHub 网页编辑器生成托管播放链接）
