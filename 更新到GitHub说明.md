# 如何将本次修改推送到 GitHub

本次修改已完成在本地文件中，但由于当前工具的 GitHub 接口对该仓库没有写入权限，需要通过你本地的 git 推送更新。

## 推送步骤

在本目录（`github-pages-site`）打开终端，执行：

```bash
# 1. 初始化并关联远程仓库（首次）
git init
git remote add origin https://github.com/hongweipang/ethnology-research-course.git
git branch -M main

# 2. 添加全部文件
git add .

# 3. 提交
git commit -m "优化测验难度梯度与答案随机性，修正第二章共同体意识表述，删除作者信息"

# 4. 推送（会提示输入用户名和个人访问令牌）
git push -u origin main --force
```

说明：
- 如果之前已在本目录执行过 `git init` 和 `git remote add`，跳过第 1 步。
- 推送时 GitHub 已不接受密码，需要使用**个人访问令牌**（Personal Access Token）。在 GitHub → Settings → Developer settings → Personal access tokens 生成，勾选 `repo` 权限。
- `--force` 用于覆盖远程仓库旧内容；因为这是你自己的仓库且目的是同步最新版本，可以安全使用。

## 本次修改内容

1. **随堂测验优化**（第一、三、四、五、六、七、总结章）：
   - 12 题按"基础 4 题 → 进阶 4 题 → 挑战 4 题"梯度重排，题干带难度标签
   - 正确答案位置被打散，A/B/C/D 各占 3 题，避免集中在单一选项
2. **第二章时间线修正**：按国家民委刊文，明确 2014 年 5 月第二次中央新疆工作座谈会首次提出"中华民族共同体意识"，2017 年 10 月十九大写入"铸牢中华民族共同体意识"
3. **首页**：删除作者署名行和页脚的作者信息、跳转链接

推送完成后，GitHub Pages 站点会自动更新（约 1–2 分钟）。
