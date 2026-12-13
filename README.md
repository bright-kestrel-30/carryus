# MarketPulse · 市场脉搏

> 智能市场工作台 —— 把市场看板、资金跟踪、K 线训练与个股诊断，收进一个打开即用的网页应用。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-carryus.ccwu.cc-blue)](https://carryus.ccwu.cc)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-green)](https://github.com/bright-kestrel-30/carryus)

**在线体验：[https://carryus.ccwu.cc](https://carryus.ccwu.cc)**

MarketPulse（市场脉搏）是一个面向个人投资者的智能工作台，以单页网页应用的形式部署在 GitHub Pages 上，无需安装、打开浏览器即可使用。它把日常看盘最常用的几件事——看大盘与板块、跟踪资金动向、练 K 线盘感、读快讯、做个股诊断——整合在同一个界面里，并提供深色 / 浅色主题切换，适配桌面与移动端浏览。

---

## ✨ 功能一览

工作台内置七大工具模块，可通过顶部「全部工具」菜单切换：

| 模块 | 说明 |
| --- | --- |
| 📊 **市场看板** | 大盘指数、涨跌家数与板块热力一屏总览，快速感知市场温度 |
| 🏦 **国家队跟踪** | 跟踪重要资金与机构持仓动向，辅助判断资金面变化 |
| 🕯️ **K 线训练** | 模拟历史 K 线走势进行盘感训练，复盘买卖决策 |
| ⚡ **金十增强** | 财经快讯聚合与增强阅读，重要消息不错过 |
| 🤖 **智能分析** | 对市场与个股进行智能化梳理，生成结构化分析结论 |
| 🩺 **诊断个股** | 输入股票代码即可获得个股诊断报告 |
| 🐉 **双龙戏珠** | 特色选股 / 形态策略工具 |

其他体验细节：

- 🌗 **深色 / 浅色双主题**，一键切换，护眼看盘
- 📱 **响应式布局**，手机、平板、桌面均可流畅使用
- 🚀 **零安装**，纯静态部署，加载快、无后端依赖
- 🔖 支持将常用工具加入「我的收藏」，打造个人工作台

## 🖼️ 界面截图

首页为「智能工作台」布局：顶部是品牌与工具导航，中部是常用工具入口，下方依次是市场总览卡片与功能分区。

截图的拍摄规范、命名约定与各界面说明见 [docs/screenshots.md](docs/screenshots.md)。

## 🚀 快速开始

### 在线使用（推荐）

直接访问 **[carryus.ccwu.cc](https://carryus.ccwu.cc)** 即可，无需注册、无需安装。

### 本地运行

仓库根目录的 `index.html` 是已构建好的单文件应用，克隆仓库后用任意静态服务器打开即可：

```bash
git clone https://github.com/bright-kestrel-30/carryus.git
cd carryus
python3 -m http.server 8000
```

然后在浏览器打开 `http://localhost:8000`。也可以直接用浏览器打开 `index.html`，但部分浏览器对本地文件的限制可能影响个别功能，推荐使用静态服务器方式。

### 从源码构建

完整源码以压缩包形式存放在仓库根目录：**`MarketPulse-最新源文件.zip`**。解压后结构如下：

```text
MarketPulse-最新源文件/
├── shell.html        # 应用外壳页面（入口模板）
├── design/           # 设计与样式资源（CSS / 主题）
├── src/
│   └── modules/      # 七大工具模块源码（HTML / CSS / JavaScript）
└── ...               # Python 构建脚本等
```

构建流程由 Python 脚本驱动：将 `shell.html` 外壳、`design/` 样式与 `src/modules/` 下的七个模块组装、内联，生成最终的单文件 `index.html` 发布到 GitHub Pages。具体构建命令以压缩包内脚本与说明为准。

## 🧱 技术栈

| 层 | 技术 |
| --- | --- |
| 前端 | HTML5 / CSS3 / JavaScript（原生，无框架依赖） |
| 构建 | Python 脚本组装模块，产出单文件应用 |
| 部署 | GitHub Pages + 自定义域名（`CNAME` → carryus.ccwu.cc） |
| 形态 | 单页应用（SPA），深色 / 浅色双主题，响应式布局 |

## 📂 仓库结构

```text
carryus/
├── index.html                    # 线上应用（构建产物，请勿删除）
├── CNAME                         # GitHub Pages 自定义域名
├── MarketPulse-最新源文件.zip     # 完整源码压缩包（src/modules 七模块 + design + shell.html）
├── README.md                     # 本文件
├── CHANGELOG.md                  # 更新日志
├── CONTRIBUTING.md               # 贡献指南
├── LICENSE                       # MIT 开源许可证
├── .gitignore                    # Git 忽略规则
└── docs/                         # 项目文档
    ├── README.md                 # 文档索引
    ├── usage.md                  # 使用指南
    ├── architecture.md           # 架构与构建说明
    ├── screenshots.md            # 截图说明
    └── roadmap.md                # 详细路线图
```

## 📚 文档

- [使用指南](docs/usage.md) —— 七大工具的用法与看盘流程建议
- [架构说明](docs/architecture.md) —— 模块划分、构建与部署流程
- [截图说明](docs/screenshots.md) —— 界面截图规范与说明
- [路线图](docs/roadmap.md) —— 从网页版到 App 的详细规划
- [更新日志](CHANGELOG.md) —— 版本变更记录
- [贡献指南](CONTRIBUTING.md) —— 如何参与开发

## 🗺️ 路线图

MarketPulse 正从网页工具逐步走向原生 App，计划最终上线苹果 App Store（苹果商城）：

- [x] **网页版上线**：单文件应用部署 GitHub Pages，绑定自定义域名 carryus.ccwu.cc
- [x] **七大工具模块**：市场看板、国家队跟踪、K 线训练、金十增强、智能分析、诊断个股、双龙戏珠
- [x] **开源仓库完善**：源码归档、README、文档、更新日志、贡献指南与 MIT 许可证
- [ ] **移动端体验优化**：针对手机浏览进一步打磨布局、手势与加载速度，为 App 化做准备
- [ ] **App 开发**：将工作台做成 iOS App，复用现有模块逻辑，接入原生通知与桌面小组件
- [ ] **TestFlight 内测**：邀请种子用户内测，收集反馈并迭代
- [ ] **上线苹果商城**：提交 App Store 审核，正式发布 iOS 版 MarketPulse
- [ ] **持续迭代**：根据用户反馈扩展数据源、分析模型与个性化功能

详细阶段规划见 [docs/roadmap.md](docs/roadmap.md)。

## ❓ 常见问题

**需要注册账号吗？** 不需要，打开 [carryus.ccwu.cc](https://carryus.ccwu.cc) 即可使用全部工具。

**数据是实时的吗？** 行情与资讯数据来自公开数据源，可能存在延迟，仅供学习与研究参考。

**可以二次开发吗？** 可以。本项目以 MIT 许可证开源，源码在 `MarketPulse-最新源文件.zip` 中，欢迎 Fork 与贡献，见 [CONTRIBUTING.md](CONTRIBUTING.md)。

**什么时候出 App？** 已列入路线图：计划开发 iOS App 并上线苹果 App Store，进度见 [docs/roadmap.md](docs/roadmap.md)。

## ⚠️ 免责声明

本项目仅供学习、研究与技术交流使用，所展示的行情、分析与诊断结果不构成任何投资建议。市场有风险，投资需谨慎；据此操作，风险自担。数据来源为公开渠道，准确性与实时性不作保证。

## 🤝 参与贡献

欢迎提交 Issue 与 Pull Request！开始之前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 开源。
