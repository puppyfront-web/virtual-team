# 📦 Virtual Team - 安装指南

## TRAE

### 方法 1：手动安装（推荐）

```bash
# 创建 skill 目录
mkdir -p .trae/skills/virtual-team

# 复制 SKILL.md
cp virtual-team/SKILL.md .trae/skills/virtual-team/
```

### 方法 2：命令行

在 TRAE 中直接说：
```
安装 virtual-team skill
```

---

## Claude Code

### 方式 1：手动安装

```bash
# 全局安装
mkdir -p ~/.claude/skills/virtual-team
cp SKILL.md ~/.claude/skills/virtual-team/

# 项目内安装
mkdir -p .claude/skills/virtual-team
cp SKILL.md .claude/skills/virtual-team/
```

### 方式 2：使用 claude 命令

```bash
claude skill add virtual-team --local
```

---

## OpenClaw Codex

### 手动安装

```bash
# 全局安装
mkdir -p ~/.openclaw/skills/virtual-team
cp SKILL.md ~/.openclaw/skills/virtual-team/

# 项目内安装
mkdir -p .openclaw/skills/virtual-team
cp SKILL.md .openclaw/skills/virtual-team/
```

---

## Cursor

### 手动安装

```bash
# 全局安装
mkdir -p ~/.cursor/skills/virtual-team
cp SKILL.md ~/.cursor/skills/virtual-team/

# 项目内安装
mkdir -p .cursor/skills/virtual-team
cp SKILL.md .cursor/skills/virtual-team/
```

---

## Gemini CLI

### 手动安装

```bash
# 全局安装
mkdir -p ~/.gemini/skills/virtual-team
cp SKILL.md ~/.gemini/skills/virtual-team/

# 项目内安装
mkdir -p .gemini/skills/virtual-team
cp SKILL.md .gemini/skills/virtual-team/
```

---

## 其他 AI 助手

### 通用方式

将 `SKILL.md` 文件内容直接复制到 AI 助手的自定义指令或系统提示中。

### 注意事项

- 部分平台可能不支持 YAML frontmatter
- 可以只复制 `# Role` 和 `# Instructions` 部分
- description 字段可以用作简要描述

---

## 验证安装

安装完成后，对 AI 说：

```
用 virtual-team 生成一个自媒体运营团队
```

如果 AI 识别到 skill，会生成类似以下结构：

```
├── agents/
├── harness/
├── roles/
├── workflow/
├── AGENTS.md
└── package.json
```

---

## 目录结构要求

大多数平台期望以下结构：

```
virtual-team/
└── SKILL.md    # 必须命名为 SKILL.md
```

某些平台（如 Claude Code）支持：

```
virtual-team/
├── SKILL.md
├── sub-skill-1.md
└── sub-skill-2.md
```

---

## 故障排除

### AI 没有识别 skill

1. 确认文件命名为 `SKILL.md`
2. 确认放在正确的目录位置
3. 尝试重启 AI 助手
4. 确认 YAML frontmatter 格式正确

### 权限问题（Linux/Mac）

```bash
chmod +x SKILL.md
```

---

## 更新 Skill

更新 `SKILL.md` 后，重新执行安装命令即可。

---

## 卸载

删除对应的 skill 目录即可：

```bash
# 例如 Claude Code 全局
rm -rf ~/.claude/skills/virtual-team
```
