# Frontend Linktree

通过 AI 编程助手（如 Claude Code 等），无需掌握任何前端开发知识，一键将简单的个人简介和社交链接转化为**极致精美、自带微动效、完美适配移动端**的单文件个人数字名片（Link In Bio）。

## 🌟 核心特色

- **零依赖 (Zero Dependencies)**：最终生成的是一个 `100%` 纯正的结构化单文件 `index.html`。所有高级 CSS 动效都在文件内部，没有 NPM 依赖，没有复杂的 Webpack/Vite 打包，十年后你的名片依然能在任何浏览器中丝滑运行。
- **视觉驱动 (Show, Don't Tell)**：不知道“什么是拟态风”？没关系！AI 会直接为你提供 3 种极具视觉冲击力的风格提案，你只需要回复“1”、“2”或“3”。
- **高级微动效 (Micro-Interactions)**：一个优秀的个人主页不能只有死板的按钮。本项目通过极致调优的 CSS `transition` 和 `:hover` 伪类，实现了类似于物理积木按压、玻璃拟态悬浮等高级别的前端阻尼感和呼吸感。
- **免服务器费**：你可以把这个生成的 `.html` 文件直接扔到 GitHub Pages、Vercel 或 Cloudflare Pages 上，0 成本绑定自己的域名，瞬间上线。

---

## 💻 包含的视觉风格 (Style Presets)

1. **Fluid Glassmorphism (拟态玻璃潮酷风)**
   - **Vibe**：Apple VisionOS 风格。带有多彩动态流动的 CSS 渐变背景底层，配合半透明磨砂玻璃按钮，极具未来感与高级张力。
2. **Neo-brutalism (新粗野主义)**
   - **Vibe**：Figma 与硅谷极客最爱的张扬风格。高明度纯色背景、极粗的黑色硬边框、偏移的深色阴影。点击时有真实的物理按压弹簧感。
3. **Monochrome Minimal (极致单色极简风)**
   - **Vibe**：克制、建筑学与高级编辑部美学。纯白无边框，极细的无衬线字体，利用排版留白呼吸。极简中的奢华体验。

---

## 🛠️ 如何安装 (安装至你的 AI 助手)

### 对于 Claude Code / 命令行 AI 用户：

1. 克隆本仓库或直接下载 `SKILL.md` 和 `STYLE_PRESETS.md` 文件。
2. 将这 2 个核心指令文件放置在你的 AI 助手（如 Claude）的技能目录下。例如：
   ```bash
   mkdir -p ~/.claude/skills/frontend-linktree
   cp SKILL.md STYLE_PRESETS.md ~/.claude/skills/frontend-linktree/
   ```

---

## 🎮 使用方法

直接在对话框中唤醒技能，并给它提供一些基础素材（如果不给，它也能帮你瞎编一个测试用）：

```text
/frontend-linktree > "帮我生成一个个人名片主页。我是 Alex，一个前端开发者兼独立播客主播。我的 GitHub 是 xxx，Twitter 是 xxx，再帮我加一个 Buy Me a Coffee 的链接。"
```

### AI 的标准工作流：
1. **理解分析**：AI 分析你的简介文字、提取出所有你的社交媒体并自动寻找到相应的 Icon (Lucide/FontAwesome)。
2. **三选一提案**：AI 阅读 `STYLE_PRESETS.md`，向你推销 3 种上述的高级设计风格。
3. **你做选择**：你只需回复数字（例如：“我觉得**风格 1**不错”）。
4. **得到成品**：AI 将直接为你写出一个包含所有内容和动画的高级单 HTML 文件，你可以立即在手机或电脑浏览器中打开预览。

---

## 💡 产品哲学

1. **你不需要成为设计师，你只需要做出反应**。（You don't need to be a designer. You just need to react to what you see.）
2. **所有的依赖项最终都会变成技术债**。（Dependencies are debt. A single HTML file will work forever.）
3. **平庸是令人遗忘的，你的个人主页应该像艺术品**。（Generic is forgettable. Every profile should feel custom-crafted.）

---

## 📄 License
MIT License - 随心所欲地使用、修改并分享！
