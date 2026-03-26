# 🚀 Virtual Team - AI 虚拟团队

基于 Harness Engineering 规范的 AI 多角色协作系统。

## 🎯 简介

**Virtual Team** 让你的 AI 助手具备虚拟团队协作能力：

- 🤝 **团队模式** - 复杂任务启动多角色团队
- 💪 **单兵模式** - 简单任务秒级完成

## 📦 安装

### TRAE
将 `SKILL.md` 复制到 `.trae/skills/virtual-team/` 目录

### Claude Code
```bash
claude mcp add virtual-team --scope user -- npx -y @your-org/virtual-team
```

### 其他 AI 助手
直接复制 `SKILL.md` 内容到你的 AI 助手中使用

## 🎮 使用方法

**说人话就行：**

```
帮我做个博客系统
写个用户登录功能，用 JWT
这个登录有 bug，帮我看看
生成小红书种草文案，主题是春季护肤
做个电商网站
```

## 🏗️ 角色体系

| 角色 | 职责 |
|------|------|
| 📋 产品经理 | 需求分析、PRD 撰写 |
| 🏗️ 架构师 | 系统设计、技术选型 |
| 💻 工程师 | 代码开发、API 实现 |
| 🔍 QA | 代码审查、Bug 检测 |
| 📊 运营 | 内容策划、数据分析 |

## 📄 文件结构

```
virtual-team/
├── SKILL.md      # Skill 规格定义
├── README.md     # 本文档
├── LICENSE       # MIT 许可证
└── .gitignore    # Git 忽略文件
```

## 🔄 工作流程

```
用户请求 → 复杂度评估 → 分流
                          ├── 简单 → 单兵模式 → 完成
                          └── 复杂 → 团队模式 → 完成
```

## 📄 许可证

MIT License
