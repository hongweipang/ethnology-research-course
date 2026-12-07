# 社会科学研究手册 · 民族学博士互动教学网站

《社会科学研究手册：民族学经典理论、中国化实践与 Stata 实证技术》配套互动教学网站，面向西藏大学民族学博士研究生。主编：庞洪伟（西藏大学教授、博士研究生导师）。

## 文件说明

| 文件 | 说明 |
|---|---|
| `index.html` | 网站首页（入口页）：课程介绍、学习路径、8 张章节卡片、互动工具箱、方法论、课堂趣味角 |
| `ch1.html` | 第一章：马克思主义民族理论的历史发展与核心框架 |
| `ch2.html` | 第二章：民族理论与政策的中国化实践 |
| `ch3.html` | 第三章：马克思主义民族研究的方法论体系 |
| `ch4.html` | 第四章：Stata 在民族研究中的实证分析技术 |
| `ch5.html` | 第五章：跨学科视角下的民族问题研究 |
| `ch6.html` | 第六章：案例研究与政策评估实践 |
| `ch7.html` | 第七章：案例研究如何做与如何写 |
| `ch8.html` | 总结：从"正确"到"有趣"——博士生如何提出好问题 |
| `.nojekyll` | 空文件，指示 GitHub Pages 跳过 Jekyll 构建，直接发布原始文件 |

所有页面都是**自包含**的（CSS 与 JavaScript 内联，无外部图片、字体、CDN 或网络依赖），因此无需安装任何依赖，上传即可运行。

## 部署到 GitHub Pages（三种方式）

### 方式一：网页上传（最简单）

1. 登录 GitHub，点击右上角 `+` → `New repository` 新建仓库。
   - Repository name 任意，例如 `sssh-handbook-site`
   - 选择 `Public`（GitHub Pages 免费版要求公开仓库）
   - **不要**勾选 "Add a README file" 等初始化选项，保持空仓库
2. 进入新仓库页面，点击 `Add file` → `Upload files`。
3. 将本目录下**全部文件**（包括 `.nojekyll`，需在文件管理器中开启"显示隐藏文件"才能看到）拖拽上传。
4. 点击 `Commit changes` 提交。
5. 进入仓库 `Settings` → 左侧 `Pages` → `Build and deployment`：
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main`（或 `master`），文件夹选择 `/ (root)`
   - 点击 `Save`
6. 等待 1–2 分钟，刷新页面后顶部会显示访问地址，格式为：
   `https://<你的用户名>.github.io/<仓库名>/`

### 方式二：Git 命令行上传

```bash
# 1. 在本目录初始化仓库
git init

# 2. 添加所有文件
git add .

# 3. 提交
git commit -m "初始化民族学博士互动教学网站"

# 4. 关联远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/<你的用户名>/<仓库名>.git

# 5. 推送
git branch -M main
git push -u origin main
```

之后在仓库 `Settings` → `Pages` 中按方式一的第 5 步启用 Pages 即可。

### 方式三：使用 GitHub Desktop

1. 打开 GitHub Desktop，`File` → `New repository`，本地路径选择本目录，仓库名任意。
2. 勾选 `Publish repository` 并上传到 GitHub。
3. 在网页端仓库 `Settings` → `Pages` 中启用 Pages（Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`）。

## 使用自定义域名（可选）

若已购买域名，可在仓库根目录新建 `CNAME` 文件，内容为你想使用的域名（如 `course.example.edu`），然后在域名解析处添加一条 `CNAME` 记录指向 `<你的用户名>.github.io`，并在仓库 `Settings` → `Pages` → `Custom domain` 中填入该域名。

## 本地预览

不需要服务器，直接双击 `index.html` 即可在浏览器中打开完整网站，所有交互（章节筛选、学习进度、选题骰子、翻转卡、投票、测验计分等）均可离线使用。若希望通过 HTTP 预览（更接近 GitHub Pages 环境），可在本目录执行：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 注意事项

- 站内所有链接均为相对路径（如 `ch1.html`），在 GitHub Pages 的项目站点路径下可正常跳转，无需修改。
- 学习进度记录保存在访问者本机浏览器的 localStorage 中，不会上传，也不会在不同设备间同步。
- "打印讲义"按钮使用浏览器原生打印功能，打印样式已内置在各页面中。
- 如需修改章节内容，直接编辑对应 HTML 文件后提交即可；所有内容为纯文本 HTML，不依赖构建工具。
