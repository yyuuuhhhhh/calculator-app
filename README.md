# 前端计算器（Vue3 + Vite）

## 项目说明
本项目为 Web 程序设计课程实验一，基于 Vue3 + Vite 开发，实现多功能智能计算器。严格按照实验要求，采用组件化开发、Composition API、props/emit 通信、插槽、生命周期钩子及 localStorage 数据持久化。

## 功能实现
### 1. 基础计算
- 加、减、乘、除、取余
- 数字输入、小数点（防重复）
- AC（全清）、C（清当前）、回退
- 连续运算、除零错误处理

### 2. 科学计算（全部实现）
- 三角函数：sin、cos、tan
- 开方：√
- 幂运算：x²、x³
- 对数：log、ln
- 常数：π、e

### 3. 进阶功能
- 历史记录：localStorage 持久化、保留10条、清空、复用结果
- 单位转换：长度、重量、温度
- 键盘快捷键：数字、运算符、Enter、Escape、Backspace
- 主题切换：深色/浅色模式

## 技术栈
- Vue 3.4 + Composition API（<script setup>）
- Vite 5
- 组件拆分、props/emit、slot、onMounted
- localStorage 数据持久化

## 运行步骤
```bash
# 安装依赖
npm install

# 启动开发服务
npm run dev
