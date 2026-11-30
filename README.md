# Yunghwei Lai 个人主页

这是一个无需构建工具的静态网站，可直接作为 `thu-unicorn.github.io` 仓库内容发布。主题和配色参考了你发来的站点：白色背景、深灰文字、蓝绿色链接、左侧个人资料栏和简洁的论文列表。

## 发布到 GitHub Pages

1. 使用 `thu-unicorn` 账号登录 [GitHub](https://github.com/thu-unicorn)。
2. 新建仓库，名称填写 **`thu-unicorn.github.io`**。如果账号使用 GitHub Free，请把仓库设为 **Public**。
3. 将本文件夹中的所有内容上传到仓库根目录，确保 `index.html` 在根目录，`assets/` 文件夹也一并上传。
4. 打开仓库 **Settings → Pages**，在 **Build and deployment** 中选择 **Deploy from a branch**，分支选 `main`、目录选 `/(root)`，保存设置。
5. 等待 GitHub Pages 部署完成，网站地址为 **https://thu-unicorn.github.io/**。

可以在网页端使用 **Add file → Upload files** 上传，也可以先在 GitHub 创建空仓库，再运行：

```bash
git clone https://github.com/thu-unicorn/thu-unicorn.github.io.git
cd thu-unicorn.github.io
# 把本文件夹的内容复制到这里，然后执行：
git add .
git commit -m "Add personal homepage"
git push origin main
```

## 关于 Private 仓库

GitHub Free 的个人 Pages 网站需要使用 Public 仓库。符合条件的付费计划可以从 Private 仓库发布 Pages，但发布出来的网站仍然对互联网公开；仓库设为 Private 不会让网页变成私密网页。请在仓库的 **Settings → Pages** 查看账号当前支持的选项。

## 更新内容

- 修改 `index.html` 中的个人介绍、论文、链接和教育经历。
- 修改 `assets/site.css` 中的配色和页面布局。
- 头像位于 `assets/profile.jpg`；论文缩略图位于 `assets/publications/`。
- 已公开发表的论文使用论文图；未公开稿件使用概念示意图，并在页面中标明。
- 新简历替换 `assets/cv.pdf`，并沿用相同文件名即可。

**隐私提醒：**所附 CV PDF 内含电话和微信号。上传后，任何访问该 PDF 的人都能看到这些信息；如不想公开，请先替换为脱敏版本。
