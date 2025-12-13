---
title: hexo使用方式
tag:
  - null
categories:
  - null
article_type: 0
no_word_count: false
no_toc: false
no_date: false
no_declare: false
no_reward: false
no_comments: false
no_share: false
no_footer: false
mathjax: false
abbrlink: 6232561b
date: 2025-12-13 18:55:34
top:
---

## 1. 创建文件
```
hexo new 文件名称
```
这个会在source/_posts 目录下生成一个新的文档，打开编辑下
图片记得提前放入source/image 目录下，没有可以创建

## 2. 生成文件
```
hexo generate
```
生成静态文件

## 3. 预览
```
hexo server
```
运行服务，打开localhost:4000 可以查看

## 4. 发布推送
```
hexo deploy
hexo publish

git add .
git commit -m '随便写，可以是今天日期'
git push -u origin master

```

vscode 的 终端git add . 添加的文件不全，用别的终端