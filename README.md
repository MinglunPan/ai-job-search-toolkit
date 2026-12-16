# AI 求职助理 · 资料包

三个 Skill，五个模板。你给材料，AI 干活，结果是一张张能直接打开的网页。

## 5 分钟上手

1. 解压资料包，打开这个文件夹（就是 `README.md` 所在的这一层）。
2. 在里面新建一个 `raw/` 文件夹，把过去两三年的项目材料拖进去：作业、报告、表格、PPT、实习文件都行。
3. 用一个能读本地文件的 AI 助手打开资料包这个文件夹，对它说：

   > 读 `skills/experience-builder/SKILL.md`，按里面的步骤处理 `raw/` 文件夹。

4. 回答它的问题。完成后用浏览器打开 `output/profile.html`。

手头还没整理好材料？先用虚构学生林悦的试一遍，对 AI 说：

> 读 `skills/experience-builder/SKILL.md`，按里面的步骤处理 `demo/lin-yue/raw/` 文件夹，结果写到 `demo/lin-yue/output/`。

只能用普通聊天窗口？看 `prompts/chat-version.md`。

## 三个 Skill

| Skill | 一句话 | 交付的网页 |
|---|---|---|
| `experience-builder` | 读你的项目文件夹，整理出个人档案 | `profile.html` |
| `job-scout` | 把愿望问成条件，去找岗位、排序、对照 JD、改简历 | `shortlist-日期.html` · `match-公司名-职位.html` |
| `job-copilot` | 每天更新进度、出简报、排复习、当面试官 | `tracker.html` · `interview-公司名-职位.html` |

按顺序用。后两个都会先读第一个生成的档案。生成的网页都在 `output/` 里。

另有一个示例：`examples/content-radar/SKILL.md`，每周看热点、起草内容、发布后复盘。它和求职无关，用来说明别的重复工作也能写成 Skill。

## 没有实习或项目？

先看 `projects.md`：各专业用公开材料一个周末能做完的 AI 项目，以及怎么让 AI 当你的 manager 给你派活。做完再回来跑第一个 Skill。

## 模板是怎么工作的

`templates/` 里每个 HTML 现在都能直接双击打开，里面是示例数据。

每个文件里有一段 `<script id="data">`，装着一份 JSON。**AI 只替换这段 JSON，版式不动。** 所以每次生成的结果长得一样，你可以一眼比较昨天和今天、这个岗位和那个岗位。

想改版式或加字段？直接告诉 AI："在 shortlist 模板里加一列签证支持。"

## Skill 是什么

就是一份写给 AI 的工作说明，纯文本，几十行，没有代码。打开任何一个 `SKILL.md` 看看，然后按你自己的习惯改。你觉得 AI 哪里做得不对，就把要求写进去，下次它就照做。

## 三件要记住的事

- **它会编数字。** 让它标出每个数字来自哪个文件，自己抽查。
- **它不替你点发送。** 投递、发邮件、改日程，都由你确认。
- **先脱敏。** 证件号、成绩单原件、别人的隐私信息不要放进 `raw/`。
