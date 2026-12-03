# EchoYou 展示页 · GitHub Pages

这个文件夹可以**直接作为 GitHub 仓库根目录上传**。开启 Pages 后，会得到一个打开即看的展示链接。

## 上传步骤

1. 在 GitHub 新建仓库（例如 `echoyou-showcase`），**不要**勾选初始化 README / .gitignore
2. 把**本文件夹内的文件**上传到仓库根目录：
   - 命令行：`git init` → `git add .` → `git commit -m "init"` → `git remote add origin <仓库地址>` → `git push -u origin main`
   - 或网页端直接把文件拖进上传区
3. 仓库 → **Settings** → **Pages** → Build and deployment
   - Source：`Deploy from a branch`
   - Branch：`main` / `(root)`
4. 保存，等 1–2 分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`

## 文件说明

| 文件 | 作用 |
|---|---|
| `index.html` | 展示首页：项目介绍 + 可交互桌宠演示 + 功能卡片 + 技术栈 |
| `pet.html` | 桌宠电波球（已加浏览器兼容层，点击可唤起完整面板） |
| `app.html` | 完整功能面板（在 iframe 中自动跳过首次引导） |
| `tray.png` | 托盘图标（备用） |
| `.gitignore` | 忽略依赖与打包产物 |

## 展示页交互

- 首页右下角电波球**可点击**，弹出完整功能面板
- 面板内五个页签都能体验：伙伴 / 回声 / 喝茶 / 随手记 / 我的
- 随手记支持按行拆条、按日周切换、粘贴截图、图文同条、主题打标
- 数据存在浏览器 `localStorage`，增删改都正常
- 按 `Esc` 或点遮罩关闭面板

## 注意

- 这是**网页展示版**：浏览器里无法真正悬浮到其他应用之上
- 真实桌宠（透明置顶、系统托盘、贴边隐藏）需要运行 Electron 版
- Electron 源码在本地父目录 `EchoYou-Desktop/`（含 `main.js`、`preload.js`、`package.json`、`启动桌宠.bat`）
- 不要把父目录的 `node_modules/`（558 MB）传上 GitHub
