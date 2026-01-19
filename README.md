# Review Master - 每日复盘大师

> 一个强大的每日复盘工作流技能，帮助你在 Claude Code 中完成深度复盘、日记记录和任务管理。

## ✨ 核心功能

- 📝 **智能日记填充** - 从语音转写或文字草稿自动提取关键信息
- 🧠 **五步骤深度复盘** - 闪光点、顶级建议、潜意识分析、灵魂问题、明日安排
- 💾 **自动归档** - 按月保存复盘记录和情绪洞察
- 📋 **滴答清单同步** - 一键将明日任务同步到滴答清单
- 🔧 **高度可配置** - 自定义个人背景、路径、模板

## 🎯 适用场景

- 每日个人复盘
- 成长反思
- 情绪管理
- 目标追踪
- 创业者/自由职业者日常管理

## 📦 安装

### 方式1: Claude Code Marketplace（推荐）

```bash
# 在 Claude Code 中执行
claude mcp add https://github.com/你的用户名/review-master
```

### 方式2: 手动安装

1. 克隆或下载此仓库
2. 复制到你的 Claude skills 目录:
```bash
cp -r review-master ~/.claude/skills/
```

## ⚙️ 配置

### 1. 配置 Vault 路径

编辑 `assets/config.json`:

```json
{
  "vault_path": "~/Documents/MyVault",
  "year": "2026",
  "journal_path": "04-Daily/日记/{year}/",
  "review_path": "04-Daily/情绪洞察/"
}
```

**参数说明**:
- `vault_path`: 你的 Obsidian vault 绝对路径
- `year`: 当前年份
- `journal_path`: 日记保存路径（相对于 vault）
- `review_path`: 复盘记录保存路径

### 2. 配置个人背景

编辑 `assets/user_profile.md`，填写你的真实信息：

```markdown
## 基础信息

- **职业**: 产品经理
- **年龄段**: 90后
- **性格特质**: INTJ，理性、独立
- **当前状态**: 寻求职业突破

## 核心目标

- **年度目标**: 完成职业转型
- **3年愿景**: 成为技术领导者

## 弱项领域

1. 情绪管理
2. 团队协作
3. 公开表达
```

**为什么需要配置？**
复盘教练会基于你的个人背景给出更精准的分析。越真实的信息，越有价值的洞察。

## 🚀 使用方法

### 启动复盘

在 Claude Code 中说：

```
开始复盘
```

或直接提供你的复盘内容：

```
今天完成了项目里程碑，和团队讨论了下周计划。
感觉很充实，但也有一些焦虑。
明天要写文档和准备分享。
```

### 完整流程

1. **Step 1**: 提取信息（从语音转写/日记草稿/关键词）
2. **Step 2**: 填充日记模板
3. **Step 3**: 五步骤深度复盘
   - 闪光点分析
   - 顶级建议（直击核心问题）
   - 顶级潜意识（能量和情绪层面）
   - 顶级问题（引发深度思考）
   - 明日安排（优先级建议）
4. **Step 4**: 情绪洞察（如需要）
5. **Step 5**: 保存复盘结果
6. **Step 6**: 同步任务到滴答清单

### 复盘输入格式

**语音转写**（最推荐）:
```
今天参加了XX会议，然后做了YY，感觉ZZ...
明天要准备AA和BB...
```

**关键词**:
```
项目里程碑、团队讨论、充实、焦虑、明天写文档
```

**日记草稿**:
```
## 今天做了什么
- 完成了项目第一阶段
- 和产品经理讨论需求

## 感受
有成就感，但担心时间不够

## 明日计划
- 写技术文档
- 准备团队分享
```

## 📁 文件结构

```
review-master/
├── SKILL.md                 # 技能主文档
├── README.md                # 本文件
├── LICENSE                  # MIT 许可证
├── assets/
│   ├── config.json          # 路径配置
│   ├── user_profile.md     # 个人背景配置
│   └── journal_template.md  # 日记模板
└── references/
    ├── review_prompt.md     # 复盘教练提示词
    └── liaofan_correction.md # 了凡改过场框架
```

## 📝 生成的文件

复盘后会在你的 Obsidian vault 中生成：

```
MyVault/
└── 04-Daily/
    ├── 日记/
    │   └── 2026/
    │       └── 2026-01-19 日记.md
    └── 情绪洞察/
        ├── 2026-01 复盘记录.md  # 按月累积
        └── 2026-01 情绪洞察.md  # 按月累积
```

## 🔌 滴答清单集成

### 配置滴答清单 MCP

确保你的 Claude Code 已配置滴答清单 MCP 服务器：

```json
{
  "mcpServers": {
    "dida365": {
      "command": "node",
      "args": ["/path/to/dida365-mcp-servers/dist/index.js"],
      "env": {
        "DIDA365_TOKEN": "Bearer your_token_here"
      }
    }
  }
}
```

### 任务同步格式

复盘中的明日安排会自动解析为滴答清单任务：

```
1. 【高优先级】写完项目文档 | 2小时 | 上午 9:00-11:00
2. 【AI辅助】整理会议记录 | 1小时 | 下午
3. 【外包】设计PPT
```

解析后：
- 任务1: 优先级高, 截止明天9:00
- 任务2: 优先级中, 截止明天14:00
- 任务3: 优先级中, 无具体时间

## 🎨 自定义

### 修改日记模板

编辑 `assets/journal_template.md`，添加你想要的章节。

### 调整复盘风格

编辑 `references/review_prompt.md`，修改复盘教练的人设和分析方式。

### 添加情绪分析框架

在 `references/` 目录添加新的分析框架文档，并在 SKILL.md 中引用。

## ❓ 常见问题

### Q: 可以不用滴答清单吗？

A: 可以。滴答清单同步是可选的，在 Step 6 时选择"不同步"即可。

### Q: 如何修改复盘的犀利程度？

A: 编辑 `references/review_prompt.md` 中的"言辞犀利"相关描述。

### Q: 支持中文以外的语言吗？

A: 理论上支持，但所有提示词和模板都是中文，需要自己翻译。

### Q: 可以同时用于多个项目吗？

A: 可以，通过修改 `config.json` 中的路径配置来实现。

### Q: 复盘记录可以导出吗？

A: 复盘记录是 Markdown 格式，可以直接在 Obsidian 中查看、编辑或导出。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 改进方向

- [ ] 支持更多任务管理工具（Notion、Todoist等）
- [ ] 添加数据可视化（进度图表、情绪曲线）
- [ ] 支持多语言
- [ ] 添加复盘统计和分析

## 📄 License

MIT License - 详见 [LICENSE](LICENSE) 文件

## 🙏 致谢

- 复盘方法论灵感来源于《复盘教练》和《了凡改过场》
- 滴答清单集成基于 [dida365-mcp-servers](https://github.com/yourusername/dida365-mcp-servers)
- 感谢所有测试用户和反馈者

---

**Made with ❤️ for personal growth and self-reflection**

如果这个技能对你有帮助，请给个 ⭐️ Star！
