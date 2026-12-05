---
title: "你好，世界！我的第一篇博客"
date: 2026-12-05T20:30:00+08:00
draft: false
tags: ["随笔", "博客指南"]
summary: "欢迎来到我的个人博客，这里附有后续如何免费写文章和自动发布的简明指南。"
---

欢迎来到你的全新个人博客！🎉

这个网站基于 **Hugo + PaperMod** 主题，并通过 **GitHub Pages + GitHub Actions** 全自动免费构建和部署。

## 如何发布新文章？

最简单的方式（无需本地安装任何软件）：

1. 打开你的 GitHub 仓库，进入 `content/posts/` 目录。
2. 点击右上角 **Add file → Create new file**。
3. 文件名填为 `你的文章名.md`（例如 `my-second-post.md`）。
4. 在开头加上如下文章头部信息，然后用 Markdown 写正文：

    ---
    title: "我的第二篇文章"
    date: 2026-12-05T21:00:00+08:00
    draft: false
    tags: ["笔记"]
    ---

    这里是正文内容……

5. 点击 **Commit changes** 提交保存。等待约 1 分钟，GitHub Actions 会自动重新构建并更新你的博客网站！

## 如何修改博客名称与简介？

打开仓库根目录下的 `hugo.toml` 文件，点击编辑图标，修改 `title`、`[params.homeInfoParams]` 里的 `Title` 和 `Content` 并提交即可。
