# Harness Align

Harness Align 是一款面向 Windows 的编码助手配置管理桌面应用. 你可以在同一个窗口里集中维护规则, Subagent, Skills 和助手配置文件, 按助手生成并安全部署到本地目录, 并通过 GitHub 私有仓库在多台设备间同步.

## 核心功能

- **公共规则与可切换 Layer**: 集中编写共用规则并按助手指定生效范围; 通过 Layer 管理可切换的场景规则组合与顺序.
- **跨助手 Subagent 管理**: 共享一份 Subagent 正文, 分别配置各助手的参数, 自动输出各助手对应的格式与目录.
- **内置预设与自定义助手**: 首次启动自动识别本机已有助手目录, 支持从常见编码助手预设快速添加或自由自定义路径与格式.
- **Skills 发现与管理**: 从 GitHub 仓库发现, 安装和审阅更新 Skills, 或导入本机已有 Skills, 统一管理与部署.
- **可控的生成与部署**: 先预览生成内容与目标变更差异再执行部署, 仅更新本机已存在的助手目录, 保留你的额外文件并对外部修改提供确认保护.
- **多设备 GitHub 同步**: 连接 GitHub 私有仓库即可在多台设备间同步配置, Skills 与助手额外配置文件, 支持可视化差异对照, 冲突选择与逐项还原.
- **内建预览与自动更新**: 编辑区支持 Markdown 源码与预览切换; Windows 安装版内置新版本检查与一键更新.

## 快速开始

1. 前往 [GitHub Releases](https://github.com/SnowyLake/HarnessAlign/releases) 下载最新的 Windows 安装包并安装 (自带运行环境, 无需安装 Node.js 或 npm).
2. 启动应用即可自动加载或初始化 `%USERPROFILE%\.harness-align` 配置目录; 如存在旧版 `.halign` 目录会自动迁移.

## 使用文档

| 文档 | 内容 |
| --- | --- |
| [上手与日常操作](docs/usage.md) | 安装与首次启动, 应用更新, 编辑保存, 生成部署与问题排查 |
| [配置参考](docs/configuration.md) | 配置目录结构, Harness 预设与字段, Rules, Layer, Subagent 与额外文件 |
| [Skills 管理](docs/skills.md) | 登记仓库来源, 发现安装, 审阅更新, 本机导入与部署范围 |
| [GitHub 多设备同步](docs/github-sync.md) | 连接私有仓库, 首次初始化, 差异对照与冲突处理, 逐项还原与中断恢复 |
| [从源码运行与构建](docs/build.md) | 本地源码运行, 验证命令与 Windows 安装包构建 |
