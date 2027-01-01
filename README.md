# MistGlass Studio — Obsidian 圆角毛玻璃护眼工作台主题

一款面向中文知识工作者的 Obsidian 完整主题：采用低反光 **暖燕麦雾灰** 护眼底色（告别刺眼纯白）+ **大圆角半透明毛玻璃卡片**，内置 **浅色 / 深色双模式**、**Bento 工作台主页布局** 与 **Style Settings 可视化调节**。

---

## 一、安装与云端一键更新（推荐 BRAT 插件）

使用 Obsidian 社区插件 **BRAT**，以后每次让我在线修改并推送新版本后，你在 Obsidian 里点一下更新即可无痛升级，**完全不影响你的笔记内容**。

1. 打开 Obsidian **设置 → 第三方插件 → 社区插件市场**，搜索并安装 **BRAT** 并启用。
2. 打开 **BRAT 插件设置** → 点击 **Add Beta Theme**（添加测试主题）。
3. 填入本仓库地址：
   ```text
   liuyilin105224-cell/obsidian-mistglass-studio
   ```
4. 点击添加后，在 **设置 → 外观 → 主题** 中选择 **MistGlass Studio** 即可生效！
5. **日后更新**：每当我帮你修改了主题，按 `Ctrl/Cmd + P` 打开命令面板，运行 `BRAT: Check for updates to all beta themes` 即可即时刷新。

### 备用方式：手动 / Git 克隆安装
在你的 Obsidian 仓库根目录执行：
```bash
git clone https://github.com/liuyilin105224-cell/obsidian-mistglass-studio.git ".obsidian/themes/MistGlass Studio"
```
日后更新只需在 `.obsidian/themes/MistGlass Studio` 目录下运行 `git pull`。

---

## 二、快速启用中文工作台主页

1. 复制本仓库中的 [`templates/工作台主页.md`](templates/工作台主页.md) 到你的 Obsidian 仓库中。
2. 打开该笔记，切换到 **阅读视图（Reading View，`Ctrl/Cmd + E`）**，即可看到四宫格圆角毛玻璃工作台。
3. 建议配合安装社区插件 **Homepage**，将 `工作台主页` 设为每次打开 Obsidian 自动进入的主页（并勾选以阅读视图打开）。

---

## 三、自由修改版面与样式速查

| 想要的效果 | 操作方式（无需写 CSS） |
| :--- | :--- |
| 切换为 **2 列四宫格**（默认） | 笔记顶部 YAML 写 `cssclasses: [workbench]` |
| 切换为 **3 列大屏** | 笔记顶部 YAML 写 `cssclasses: [workbench-3col]` |
| 切换为 **左宽右窄（2:1）** | 笔记顶部 YAML 写 `cssclasses: [workbench-sidebar]` |
| 单张卡片**通栏拉宽** | 把卡片头改成 `> [!card\|wide] 标题` |
| 调整**卡片顺序**或增删卡片 | 直接在 Markdown 中上下移动 / 复制对应的 `> [!card]` 区块 |
| 更换**护眼底色 / 强调色 / 圆角 / 模糊度** | 安装社区插件 **Style Settings**，在设置面板里直接拖滑块实时调节 |

### 内置卡片类型
- `> [!card] 标题`：通用毛玻璃卡片（内置圆润待办复选框与彩色标签胶囊）
- `> [!projects] 标题`：项目进度条卡片（支持 `<progress value="72" max="100"></progress>`，可选 `class="terracotta"` 或 `class="olive"` 换色）
- `> [!quick-grid] 标题`：2×2 圆角毛玻璃宫格快捷入口按钮
- `> [!recent] 标题`：近期笔记列表（完美兼容手动列表与 Dataview 插件）
