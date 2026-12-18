# WeChat Hardcore Tech Skills（硬核技术科普公众号写作套件）

一套专为**硬核技术与工程科普微信公众号**打造的 Agent Skills 组合，覆盖 **3DGS、VLA、JEPA、具身智能、大语言模型（LLM）、GNSS/INS 组合导航、卡尔曼滤波（KF/EKF/ESKF）、GPS / IMU / 相机 / 激光雷达、MPC / LQR / PID 与自动控制原理** 等领域。

兼容 **Antigravity（`/`）、Codex（`$`）、Claude Code、Muse** 等支持 `SKILL.md` 规范的 Agent 工具。

## 包含的 4 个 Skills

| Skill | 环节 | 核心作用 |
| :--- | :--- | :--- |
| [`wechat-tech-writer`](./skills/wechat-tech-writer/SKILL.md) | 1. 构思与起草 | 3 问对齐受众与独家素材；先讲物理/几何直觉再列 1–3 个核心公式；防数据编造；输出微信手机端短段落结构 + Mermaid 架构图 + 5 风格候选标题与摘要 |
| [`humanizer-zh`](./skills/humanizer-zh/SKILL.md) | 2. 中文去 AI 味 | 清除模板化套话、空泛排比与机翻腔，严格保留技术事实、公式、代码块与确定程度 |
| [`baoyu-format-markdown`](./skills/baoyu-format-markdown/SKILL.md) | 3. 中文排版规范 | 修正中英文/数字混排空格、加粗标点冲突，生成 Frontmatter 元数据与标题/摘要 |
| [`baoyu-markdown-to-html`](./skills/baoyu-markdown-to-html/SKILL.md) | 4. 转公众号 HTML | 一键渲染为微信兼容内联样式 HTML，支持语法高亮、LaTeX 公式与 Mermaid 图自动渲染为高清 PNG |

## 安装方法

### 方式一：CLI 一键安装（推荐）

```bash
npx skills add TanGuilin520/wechat-tech-skills
```

### 方式二：手动克隆复制到全局 Skills 目录

```bash
git clone https://github.com/TanGuilin520/wechat-tech-skills.git
```

将仓库下 `skills/` 中的 4 个子目录复制到对应工具的全局 Skills 目录即可：

- **Antigravity / Codex / 通用标准目录**：`~/.agents/skills/`（Windows 为 `C:\Users\<用户名>\.agents\skills\`）
- **Claude Code**：`~/.claude/skills/`

## 推荐使用流水线

1. **硬核起草**：`/wechat-tech-writer 写一篇硬核科普：<主题>`
2. **去 AI 味润色**：`/humanizer-zh 润色 <article.md>`
3. **格式化与转微信 HTML**：`/baoyu-format-markdown`（可选）→ `/baoyu-markdown-to-html 把 <article.md> 转成公众号 HTML`

> 上游致谢：`humanizer-zh` 来自 [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)；`baoyu-format-markdown` 与 `baoyu-markdown-to-html` 来自 [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills)。
