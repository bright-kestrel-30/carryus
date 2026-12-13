# 更新日志（Changelog）

本项目的所有重要变更都将记录在此文件中。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

### 计划中

- 移动端体验优化，为 App 化做准备
- iOS App 开发：复用现有七大工具模块逻辑，接入原生通知与桌面小组件
- TestFlight 内测，收集种子用户反馈
- 上线苹果 App Store（苹果商城）
- 详见 [docs/roadmap.md](docs/roadmap.md)

## [1.1.0] - 2026-12-14

### 新增

- 仓库根目录归档完整源码 `MarketPulse-最新源文件.zip`（`src/modules` 七大模块 + `design` 样式 + `shell.html` 外壳，Python 构建）
- 上传仓库完善包 `repo-pack.zip`
- 专业版 `README.md`：功能一览、快速开始、源码结构、技术栈、文档索引、路线图、FAQ 与免责声明
- `LICENSE`：MIT 开源许可证
- `.gitignore`：覆盖操作系统、编辑器、Python 构建、Node、环境密钥与 iOS 开发产物
- `docs/` 文档目录：使用指南、架构说明、截图说明、路线图与文档索引
- `CHANGELOG.md` 更新日志与 `CONTRIBUTING.md` 贡献指南

### 说明

- 线上应用 `index.html` 与自定义域名 `CNAME` 保持不变，网站 [carryus.ccwu.cc](https://carryus.ccwu.cc) 不受本次仓库完善影响

## [1.0.0] - 2026-12

### 新增

- MarketPulse · 市场脉搏智能工作台上线，部署于 GitHub Pages 并绑定自定义域名 carryus.ccwu.cc
- 七大工具模块：市场看板、国家队跟踪、K 线训练、金十增强、智能分析、诊断个股、双龙戏珠
- 深色 / 浅色双主题切换
- 响应式布局，适配桌面与移动端
- 「全部工具」菜单与「我的收藏」个人工作台
