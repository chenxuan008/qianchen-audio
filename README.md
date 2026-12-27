# 前尘音频工作室 · 在线下单页

修音 / 混音 / 母带 的在线下单、自动审核与后台工作台，单文件前端（HTML + 内联 CSS/JS），数据存 Supabase。

## 在线地址

- 项目页：https://hzy655.github.io/qianchen-audio/
- 站点根：https://hzy655.github.io/

## 目录

- `index.html`：完整页面（单文件，含下单、付款确认、规则、查单、审核后台、发票、操作员库）
- `gh-pages` 分支：同内容的发布分支
- `.github/workflows/gh-pages.yml`：从源站拉取最新页面并推送到 `gh-pages`

## 更新日志

- 2026-12-27：优惠设置新增「仅新客首单」；老客手机号自动隐藏新客立减，提交时二次校验。

## 更新方式

页面更新后，在 Actions 里运行 `publish-gh-pages` / `sync-site`，站点会在 1 分钟内刷新。
