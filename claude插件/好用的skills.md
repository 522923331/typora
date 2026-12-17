# Claude HUD

第一步，添加插件市场

```
/plugin marketplace add jarrodwatts/claude-hud
```

**第二步：安装插件**

```
/plugin install claude-hud
```

安装完成后，执行 `/reload-plugins`重新加载插件，否则会报错

**第三步：配置状态栏**

```
/claude-hud:setup
```

setup 过程会让你选择要开启哪些信息行：

1. **Tools activity**— 建议勾选。实时显示 Claude 在读文件、编辑文件还是搜索代码，不用盯着日志看。
2. **Agents & Todos**— 建议勾选。显示子 Agent 运行状态和任务完成进度，跑复杂任务时很有用。
3. **Session info**— 可选。显示会话时长和 CLAUDE.md、MCP 等配置数量，对调试环境配置有帮助。
4. **Session name**— 一般不需要。除非你经常用 `/rename`给会话起名字。
5. 自定义行 — 不需要填，直接跳过即可。

选完之后，**重启 Claude Code**





# agent-skills

谷歌的agent-skills

```
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

## superpowers

```text
claude plugin install superpowers
```

## Planning with Files

```text
claude plugin marketplace add OthmanAdi/planning-with-files
claude plugin install planning-with-files

```

## ui-ux-pro-max

```text
claude plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
claude plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

## code-review

```text
claude plugin install code-review
```

## code-simplifier

```text
claude plugin install code-simplifier
```

## Webapp Testing

```text
claude plugin marketplace add anthropics/skills
claude plugin install example-skills@anthropic-agent-skills
```

## ralph-loop

```text
claude plugin install ralph-loop

# 使用示例
/ralph-loop:ralph-loop"实现用户认证模块。完成标准：JWT 登录注册、测试通过、README 更新。完成后输出 COMPLETE"--max-iterations 20 --completion-promise"COMPLETE"
```



