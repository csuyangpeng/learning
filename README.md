# learning

个人学习笔记仓库,存放学习相关的东西、踩坑记录和环境配置笔记。

## 结构

```
learning/
├── docs/          # 各类笔记(markdown / word)
│   ├── claude-code.md                            # Claude Code 系统性笔记(官方文档整理)
│   ├── claude-code-vscode-setup.md               # Claude Code 插件 + VS Code 设置
│   ├── deepseek-dsh-cli.md                       # DeepSeek dsh CLI 与 web UI 用法
│   ├── ai-engineer-roadmap.md                    # roadmap.sh AI Engineer 学习路线梳理
│   ├── assets/                                   # md/docx 中引用的图片
│   ├── fusion_plan_markdown.zip                  # Markdown + 图片打包
│   └── claude-code.md / claude-code-vscode-setup.md / deepseek-dsh-cli.md  # 其他笔记
├── .claude/skills/
│   ├── going-out-checklist/                      # 外出携带物品清单 skill
│   └── kids-tutor/                               # 小学一/三年级辅导 skill(不直接给答案)
└── README.md
```

## 内容索引

| 文档 | 内容 |
|------|------|
| [docs/claude-code.md](docs/claude-code.md) | Claude Code 系统性笔记:概述与特性、安装认证、Slash 命令、CLI 参数、权限安全、MCP/Hooks/Skills、settings.json 配置引用、踩坑 |
| [docs/claude-code-vscode-setup.md](docs/claude-code-vscode-setup.md) | Claude Code 插件的"两个 Claude Code"问题、`.claude/settings.json` 与 VS Code `settings.json` 的边界、DeepSeek 环境变量配置 |
| [docs/deepseek-dsh-cli.md](docs/deepseek-dsh-cli.md) | `@deepseek-ai/dsh` CLI 的安装、`dsh web` 启动浏览器 UI、常用子命令 |
| [docs/ai-engineer-roadmap.md](docs/ai-engineer-roadmap.md) | roadmap.sh AI Engineer 路线图梳理:LLM 基础、AI Models、Prompt/Context Engineering、Embeddings/Vector DB、RAG、AI Agents/MCP、多模态、评测与可观测性 |
| [.claude/skills/going-out-checklist/SKILL.md](.claude/skills/going-out-checklist/SKILL.md) | 外出携带物品 skill:按场景/天数/天气生成分类勾选清单,`/going-out-checklist` 调用 |
| [.claude/skills/kids-tutor/SKILL.md](.claude/skills/kids-tutor/SKILL.md) | 一年级/三年级小朋友辅导 skill:苏格拉底式提问引导,不直接给答案,`/kids-tutor` 调用 |

## 说明

- 创建日期:2026-08-29
- 环境:Windows 11 / VS Code / Node v24
- 涉及敏感信息的文档中,**API Token 一律不记录真实值**,以占位符代替。
