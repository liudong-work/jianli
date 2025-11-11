# 个人简历博客（Vue 3 + Vite）

一个使用 Vue 3 构建的个性化简历博客模板，突出 React Native、Node.js 与 Vue 等核心技术能力，适合展示个人信息、项目经验与文章内容。

## ✨ 功能特点

- 响应式界面设计，适配桌面端与移动端
- 简历式信息模块：关于我、技能栈、工作经历、代表项目
- 博客文章列表，可扩展为动态内容
- CTA 按钮支持下载简历、邮件联系
- 清晰的代码结构与数据驱动的内容配置

## 🛠️ 技术栈

- [Vue 3](https://vuejs.org/) + 组合式 API
- [Vite](https://vitejs.dev/) 构建工具
- 原子化全局样式与组件级局部样式结合

## 🚀 快速开始

```bash
# 安装依赖
npm install

# 启动开发环境
npm run dev

# 打包生产版本
npm run build
```

启动后访问命令行输出的本地域名即可预览页面。

## 📁 目录说明

- `src/App.vue`：核心页面布局与数据定义
- `src/style.css`：全局样式与色彩变量
- `public/`：静态资源目录

## 🧩 自定义内容

- 修改 `profile`、`skills`、`experiences` 等常量即可调整显示信息
- 将 `resumeUrl` 替换为真实的简历下载链接
- 扩展 `blogPosts` 列表可展示更多文章摘要

欢迎 Fork 或基于此模板继续打造属于自己的在线名片。*** End Patch
