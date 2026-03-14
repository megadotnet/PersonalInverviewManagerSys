# 面试记录管理系统（Vue.js）

一个轻量、可直接使用的面试记录管理系统，支持新增、编辑、筛选与统计，所有数据保存在浏览器本地，开箱即用。

## 主要功能
- 记录管理：新增、编辑、删除面试记录
- 搜索与筛选：按关键词、状态、方式、日期范围筛选
- 进度概览：总记录、待定、通过、未通过统计
- 快速复盘：评分、标签与备注统一管理
- 本地存储：使用 localStorage 持久化保存

## 技术栈
- Vue 3
- Vite

## 快速开始
```bash
npm install
npm run dev
```

## 生产构建
```bash
npm run build
```

## 本地预览构建产物
```bash
npm run preview
```

## 目录结构
```text
src/
  App.vue        # 主要功能与界面
  style.css      # 全局样式
  main.js        # 应用入口
```
