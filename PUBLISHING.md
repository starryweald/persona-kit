# 发布到 GitHub — 教程

## 第一步：初始化本地仓库

```bash
cd ~/.workbuddy/skills/persona-kit   # 或你放这个仓库的路径

git init
git add .
git commit -m "feat: initial release of persona-kit"
```

---

## 第二步：在 GitHub 创建新仓库

1. 打开 https://github.com/new
2. Repository name：`persona-kit`
3. Description（建议填）：
   ```
   Evidence-based personal profile system for AI assistants. Anti-sycophancy design with blind calibration tests.
   ```
4. 选 **Public**
5. **不要**勾选"Add a README file"（本地已有）
6. 点击 **Create repository**

---

## 第三步：推送到 GitHub

GitHub 创建仓库后会显示一段命令，按以下执行：

```bash
git remote add origin https://github.com/你的用户名/persona-kit.git
git branch -M main
git push -u origin main
```

---

## 第四步：设置仓库信息（提升可发现性）

在仓库页面右上角点击齿轮图标，填写：

- **Description**：同上
- **Website**：（可留空，或填 Hacker News 帖子链接）
- **Topics**（标签，逐个添加）：
  ```
  ai  llm  prompt-engineering  personalization  chatgpt  claude
  ai-agents  productivity  self-knowledge  anti-sycophancy
  ```

---

## 第五步：确认 .gitignore 生效

```bash
git status
```

输出中应该**看不到**任何 `profile/*.md`、`ledger/*.md`、`export/*.md`（非 template 版）。
如果看到了，说明你在本地填写了个人档案，要先确认不会被推送。

---

## 可选：发 Hacker News（大幅提升曝光）

标题建议：

```
Show HN: persona-kit – evidence-based personal profile system for AI assistants
```

正文要点（500 字以内）：

1. **问题**：告诉 AI "我喜欢简洁" 没用——自述不可靠，而且研究显示个性化档案反而增加附和。
2. **做法**：用结构化访谈 + 证据账本 + 盲选校准测试，把"档案"当科学仪器，而不是偏好清单。
3. **核心设计决定**：CAPS 条件式条目（"如果 X 就 Y"）、denied.md 永久封存错误推断、挑战契约。
4. **一句话**：The profile is a scientific instrument, not a mirror.

发帖地址：https://news.ycombinator.com/submit

最佳发帖时间（UTC）：**周一至周三 14:00–16:00**（对应北京时间 22:00–24:00）

---

## 可选：发布后维护

- 有人提 Issue 或 PR 时，核心改的是 `DESIGN.md`、`SKILL.md`、`interview/`——这三个文件是项目的骨架。
- `profile/` 和 `ledger/` 是个人数据，永远不要合并他人的 PR 进这两个目录。
- 版本号建议：每次修改方法论（DESIGN.md）时 bump minor version，仅修改模板时 patch。

---

## 文件清单（将被推送的，共 33 个）

```
.gitignore
CHANGELOG.md
DESIGN.md
LICENSE
PUBLISHING.md
README.md
README.zh.md
SKILL.md
export/full.template.md
export/portable.template.md
interview/method.md
interview/plan.md
interview/question-bank.md
ledger/archive.template.md
ledger/calibration.template.md
ledger/changelog.template.md
ledger/denied.template.md
ledger/evidence.template.md
profile/00-core.template.md
profile/10-cognition.template.md
profile/11-aesthetics.template.md
profile/12-voice.template.md
profile/13-drive.template.md
profile/20-values.template.md
profile/21-epistemics.template.md
profile/22-worldview.template.md
profile/23-knowledge.template.md
profile/24-collab.template.md
profile/30-narrative.template.md
profile/40-strengths.template.md
profile/41-tensions.template.md
profile/50-aspirations.template.md
profile/boundaries.template.md
profile/season.template.md
```
