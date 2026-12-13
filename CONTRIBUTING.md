# 贡献指南（Contributing）

感谢你对 MarketPulse · 市场脉搏的兴趣！无论是报告 Bug、提出功能建议、改进文档，还是提交代码，都非常欢迎。

## 参与方式

### 报告问题 / 提出建议

通过 [Issues](https://github.com/bright-kestrel-30/carryus/issues) 提交，并尽量包含：

- 问题描述：发生了什么、期望发生什么
- 复现步骤：从打开 [carryus.ccwu.cc](https://carryus.ccwu.cc) 开始的操作路径
- 环境信息：设备、操作系统、浏览器及版本
- 截图或录屏（注意遮挡个人敏感信息）

功能建议请说明使用场景与预期效果；与 App 路线图相关的想法可参考 [docs/roadmap.md](docs/roadmap.md) 后再提出。

### 提交代码

1. Fork 本仓库
2. 基于 `main` 创建功能分支：`git checkout -b feat/你的功能` 或 `fix/你的修复`
3. 完成修改并本地验证（见下方「本地开发」）
4. 提交并推送分支，发起 Pull Request，说明改动内容与验证方式

## 本地开发

### 运行线上版本

```bash
git clone https://github.com/bright-kestrel-30/carryus.git
cd carryus
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

### 修改源码

完整源码在仓库根目录的 `MarketPulse-最新源文件.zip` 中：

```text
MarketPulse-最新源文件/
├── shell.html        # 应用外壳页面
├── design/           # 设计与样式资源
├── src/modules/      # 七大工具模块（市场看板 / 国家队跟踪 / K 线训练 /
│                     #  金十增强 / 智能分析 / 诊断个股 / 双龙戏珠）
└── ...               # Python 构建脚本
```

- 前端为原生 HTML / CSS / JavaScript，无框架依赖
- 修改模块后，用压缩包内的 Python 构建脚本重新组装生成单文件 `index.html`
- 提交前请在桌面与移动端尺寸下分别检查布局，并验证深色 / 浅色双主题

## 重要约定

- **不要删除 `index.html`**：它是 GitHub Pages 线上应用的入口，删除会导致网站下线
- **不要删除或改动 `CNAME`**：它绑定自定义域名 carryus.ccwu.cc
- 不要提交密钥、Token、`.env` 等敏感文件（`.gitignore` 已覆盖常见情况）
- 不要提交本地解压的源码工作副本与构建临时产物
- 涉及行情与分析结论的文案，需保留「不构成投资建议」的免责声明口径

## 提交规范

提交信息建议采用简洁的祈使句，并带上类型前缀：

```text
feat: 新增个股诊断导出功能
fix: 修复市场看板在移动端的溢出问题
docs: 更新使用指南
design: 调整深色主题配色
chore: 更新 .gitignore
```

## 文档贡献

文档位于 `docs/` 目录：

- `docs/usage.md` 使用指南
- `docs/architecture.md` 架构与构建说明
- `docs/screenshots.md` 截图说明（新增截图请遵循其中的命名规范）
- `docs/roadmap.md` 路线图

修改功能的同时请同步更新对应文档，并在 `CHANGELOG.md` 的「未发布」部分记录变更。

## 行为准则

请保持友善、尊重与就事论事。讨论聚焦于产品与技术本身，不发布广告、垃圾信息或与项目无关的内容。

## 许可证

参与贡献即表示你同意你的贡献以本项目的 [MIT License](LICENSE) 发布。
