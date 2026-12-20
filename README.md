# anti-aislop

面向程序员的 Anti-AI-Slop 规范与审查指南。用于约束编程 Agent 的输出质量。

## 使用方式

```bash
# 安装 Skill
npx skills add minimAluminiumalism/anti-aislop

# Antigravity 插件包挂载
git clone https://github.com/minimAluminiumalism/anti-aislop.git ~/.gemini/config/plugins/anti-aislop

# 单文件接入（项目根目录 AGENTS.md，或全局 ~/.codex/AGENTS.md、~/.gemini/GEMINI.md）
curl -fsSL https://raw.githubusercontent.com/minimAluminiumalism/anti-aislop/main/AGENTS.md -o AGENTS.md
```

按模块单独引用时，可直接选用 `rules/` 目录下的对应规范文件（如在 `~/.claude/CLAUDE.md` 中通过 `@` 导入，或放入 `~/.gemini/config/rules/`）。
