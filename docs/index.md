---
layout: home

hero:
  name: ViteDocs
  text: 扁平化二次元文档站
  tagline: 双仓架构 · 公开内容 · 私有主题 · 自动同步
  actions:
    - theme: brand
      text: 快速开始
      link: /guide/introduction
    - theme: alt
      text: 在 GitHub 上查看
      link: https://github.com/hpp-bot/vitedocs-content

features:
  - icon: 📦
    title: 双仓架构
    details: 公开仓库存储文档内容，私有仓库托管主题样式，两者通过 CI/CD 自动联动
  - icon: 🎨
    title: 扁平化二次元风格
    details: 粉色系渐变主题，Noto Sans SC 字体，流畅圆角设计，支持深色模式
  - icon: ✏️
    title: GitHub 在线编辑
    details: 每篇文档底部提供"在 GitHub 上编辑此页"按钮，可直接在线修改内容
  - icon: ⚡
    title: 自动构建部署
    details: GitHub Actions 自动同步主题、构建文档并部署到 GitHub Pages
  - icon: 🔒
    title: 主题私有化
    details: 主题样式代码保存在私有仓库，防止开源，同时保持内容开源可协作
  - icon: 🔄
    title: 一键更新
    details: 修改主题后只需推送 commit，CI 自动完成同步和重新构建
---

## 快速开始

```bash
# 克隆公开仓库
git clone https://github.com/hpp-bot/vitedocs-content.git
cd vitedocs-content
```

## 项目架构

| 仓库 | 类型 | 内容 | 访问方式 |
|------|------|------|----------|
| `vitedocs-content` | Public | 文档内容 (Markdown) | 公开克隆 |
| `vitedocs-theme` | Private | 主题样式 (CSS/组件) | 仅通过 CI/CD 拉取 |
| `hpp-bot.github.io` | Public | GitHub Pages 部署 | 用户访问 |

两者的联动方式：
1. 修改私有仓库的 `.vitepress/theme/` 文件
2. 推送 commit，触发 GitHub Actions workflow
3. Workflow 自动克隆公开仓库的文档内容并构建
4. 自动部署到 GitHub Pages

详细文档请查看 [双仓架构指南](/guide/dual-repo-architecture)。
