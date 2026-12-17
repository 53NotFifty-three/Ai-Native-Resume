# AI-Native Resume

用两份 Codex Skill，把一份主简历改成适合不同岗位的英文简历。每次贴入职位描述（JD），先得到一份岗位匹配分析，再得到一份可在浏览器中打开的 HTML 简历。主简历和个人资料库可以留给下一次申请继续用。

想先看效果？可以对照[英文主简历源码](Liu_Hengzhi_Resume.html)、[岗位分析示例](pre_edit_analysis_Autodesk_IAM_20260920.md)和[该岗位的 PDF 成品](PDF/Resume%20-%20Liu%20Hengzhi%20%28Autodesk%20IAM%29.pdf)。

## 两份 Skill 怎么选

| 你想做什么 | 使用哪份 Skill |
| --- | --- |
| 对照 JD 找出优势和缺口，挑选项目、调整技能顺序、改写经历 | [`$ai-native-resume`](.agents/skills/ai-native-resume/SKILL.md) |
| 保留文字，检查 HTML 排版、日期对齐、字体和打印分页 | [`$resume-format-style`](.agents/skills/resume-format-style/SKILL.md) |
| 从 JD 生成一份可投递的简历 | 在同一条消息里点名两份 Skill |

## 第一次使用

### 1. 准备自己的工作目录

下载仓库 ZIP 并解压，或运行以下命令。

```sh
git clone https://github.com/53NotFifty-three/Ai-Native-Resume.git
cd Ai-Native-Resume
```

用 Codex 打开包含 [AGENTS.md](AGENTS.md) 的仓库根目录。若只想带走模板，复制以下三项到自己的私有目录即可。

- `AGENTS.md` 规定哪些信息可以写入资料库，以及如何保存岗位版本。
- [`.agents/skills/`](.agents/skills/) 包含两份 Skill 和资料库。复制时记得包含隐藏目录 `.agents`。
- `Liu_Hengzhi_Resume.html` 提供主简历的版式。可以将它重命名为 `My_Resume.html`。

**仓库中的简历、联系方式和求职记录属于原作者。** 建议在私有目录中填写自己的信息。提交到公开仓库前，检查资料库、导出的 PDF 和申请记录是否适合公开。

### 2. 用自己的经历替换示例

把自己的简历文本贴在下面的提示词后面。也可以手动编辑[个人资料库](.agents/skills/ai-native-resume/resources/candidate_profile_db.json)，保留原有字段结构。

```text
请阅读 AGENTS.md 和两份 SKILL.md。我准备申请后端开发实习。
请把仓库中的个人资料仅作为结构示例，HTML 仅作为排版模板。
先根据我下方提供的简历，列出准备写入资料库的事实，等我确认后再写入。
确认后，用我的资料完整替换示例资料库，生成 My_Resume.html。
缺失的信息留空或省略，不要沿用示例里的姓名、链接、项目、奖项或数字。
检查网页标题、联系方式和超链接地址，列出所有改动的文件。

我的简历：
［粘贴你的简历文本］
```

### 3. 试着投一个岗位

将示例公司、职位和 JD 换成你的目标岗位。下面的提示词可以直接复制到 Codex。

```text
请使用 $ai-native-resume 和 $resume-format-style，遵循 AGENTS.md。
目标公司为 Example，岗位为 Backend Intern。
先写独立的岗位分析，指出哪些要求有经历支撑、哪些缺少证据。
再基于 My_Resume.html 和已确认的资料，为这个岗位新建一份英文 HTML 简历。
优先展示与 API、数据库和测试相关的真实经历。没有证据的技能不要添加。
保留主简历版式，尽量控制在一页 A4，检查打印样式，不生成 PDF。
不要修改主简历或资料库。完成后告诉我生成的两个文件名。

JD：
［粘贴完整职位描述］
```

运行后，先读 `pre_edit_analysis_Example_Backend_Intern_YYYYMMDD.md`，再用浏览器打开新生成的岗位版 HTML。检查姓名、链接、项目指标和日期，打开打印预览确认页数与右侧文字是否完整，最后选择 A4 并另存为 PDF。

## 后续怎么维护

- **换岗位**时重复第 3 步。岗位专属措辞留在独立 HTML 和分析文件中。资料库只保留真实经历和 SWE、AI_Infra、Backend、Embedded_HealthTech 等通用方向的表述。
- **有新成果**时先确认数字、时间和统计口径，再请 Codex 更新资料库、主简历及相关通用版本，并生成变更说明。
- **只想检查格式**时可以直接说「请用 `$resume-format-style` 检查 `My_Resume.html` 的 A4 打印样式，只列出问题，暂时不要修改文件。」

如果 Codex 没有识别 Skill，检查打开的目录下是否有 `.agents/skills/ai-native-resume/SKILL.md` 和 `.agents/skills/resume-format-style/SKILL.md`。也可以在提示词里直接指定这两个文件，让助手先读取再执行。
