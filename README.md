# 🔷 MAGI SYSTEM

> 多 AI 决策支持系统
> 灵感来源于《新世纪福音战士》（NEON GENESIS EVANGELION）

**由多个 AI 构成的集体智慧决策系统**

---

## 概述

MAGI System 是以《新世纪福音战士》中的 MAGI 系统为蓝本构建的 AI 决策支持系统。

- **MAGI**：分析问题，为多个贤者分配最优角色
- **贤者（3-7 位）**：以不同视角、不同专业性独立形成意见
- **统合回答**：MAGI 对全部贤者的意见进行分析与统合，生成最终回答

> **译名说明**：日文原文的「マギ」统一记作 **MAGI**（主控智能体，窗格 `nerv:0.0`），「賢者」统一译为**贤者**（`sage1`-`sage7`）。代码标识符与文件路径保持原样（`magi.md`、`queue/magi_to_sage.yaml` 等）。

### 用途

- 项目推进方式咨询
- 技术选型（React vs Vue 等）
- 产品意见收集
- 战略性决策
- 伦理判断

### 特点

✅ **动态角色设计**：根据问题内容自动设计最优角色
✅ **保持独立性**：每位贤者不看其他意见，独立判断
✅ **配置对立视角**：包含批判者、乐观者等，保证视角多样化
✅ **3-7 位灵活人数**：根据问题复杂度确定最优人数
✅ **事件驱动**：无轮询，节省 API 费用

---

## 系统构成

```
人类
  ↓ 提问
MAGI
  ↓ 咨询
贤者 1-7
  ↓ 意见
MAGI
  ↓ 统合回答
人类
```

### tmux 窗格布局

默认为 3 位贤者（可通过 `-n` 选项调整为 3-7 位）

**系统限制**：`-n` 最大只能指定 7。受 tmux 窗格分割限制，无法支持 8 位及以上贤者。

**所有贤者数量均采用统一的两列布局：**
```
┌──────────┬──────────┐
│          │  sage7   │
│          ├──────────┤
│          │  sage6   │
│          ├──────────┤
│   MAGI   │  sage5   │
│  (NERV)  ├──────────┤
│          │  sage4   │
│          ├──────────┤
│          │  sage3   │
│          ├──────────┤
│          │  sage2   │
│          ├──────────┤
│          │  sage1   │
└──────────┴──────────┘
```

- **MAGI**：左列全高（35% 宽度）
- **贤者**：右列纵向堆叠（65% 宽度）
- 每次分割后应用 `main-vertical` 布局，以均等分配空间

---

## 安装

### 前提条件

- tmux
- Node.js（18 及以上）
- Claude Code CLI（`npm install -g @anthropic-ai/claude-code`）

### 初始化设置

```bash
git clone https://github.com/lciel/multi-agent-magi.git
cd multi-agent-magi
chmod +x first_setup.sh launch_magi.sh
./first_setup.sh
```

---

## 使用方法

### 1. 启动系统

```bash
# 启动（3 位贤者，默认）
./launch_magi.sh
```

启动后会自动附加（attach）到 MAGI 所在的窗格（`nerv:0.0`），可立即开始提问。

**更改贤者数量：**
```bash
./launch_magi.sh -n 5  # 以 5 位贤者启动
./launch_magi.sh -n 7  # 以 7 位贤者启动（最大值）
```

**后台启动：**
```bash
./launch_magi.sh -d           # 仅启动（不附加）
tmux attach-session -t nerv   # 稍后附加
```

**tmux 基本操作：**
- `Ctrl+b d` - 分离（detach，返回后台）
- `Ctrl+b 方向键` - 切换窗格
- `Ctrl+L` - 刷新画面

### 2. 直接向 MAGI 提问

**示例**：
- 「React vs Vue 哪个好？」
- 「应该添加新功能，还是优先改进现有功能？」
- 「应该如何改进这个产品的 UI？」

MAGI 会自动：
1. 分析问题
2. 确定最优的贤者人数与角色
3. 向贤者们发起咨询
4. 统合意见并给出回答

### 3. （可选）通过 YAML 提问

需要更详细的配置时，编辑 `queue/human_to_magi.yaml`：

```yaml
question:
  id: "q_001"
  timestamp: "2026-02-02T15:30:00"
  content: "新项目在 React 与 Vue 之间该如何选择？"
  context:
    project_type: "Web 应用程序"
    team_size: 5
  sage_count: null  # null = 由 MAGI 自动决定（3-7）
  status: pending
```

然后对 MAGI 说：「queue/human_to_magi.yaml 里有提问，请处理。」

### 4. 确认回答

读取 `queue/final_answer.yaml`：

```bash
cat queue/final_answer.yaml
```

---

## 目录结构

```
multi-agent-magi/
├── CLAUDE.md                    # 系统详细规格
├── README.md                    # 本文件
├── first_setup.sh               # 首次初始化设置
├── launch_magi.sh               # 启动脚本
├── config/
│   ├── settings.yaml            # 语言、Shell 设置
│   └── magi_personas.yaml       # 人设预设
├── instructions/
│   ├── magi.md                  # MAGI 指示书
│   └── sage.md                  # 贤者指示书
├── queue/
│   ├── human_to_magi.yaml       # 人类→MAGI 提问
│   ├── magi_to_sage.yaml        # MAGI→贤者 咨询
│   ├── opinions/                # 贤者意见存储
│   │   ├── sage1_opinion.yaml
│   │   ├── sage2_opinion.yaml
│   │   └── ... (sage3-7)
│   └── final_answer.yaml        # MAGI→人类 回答
├── logs/                        # 日志
└── memory/                      # Memory MCP
```

---

## 示例：React vs Vue 技术选型

### 提问（人类）

```yaml
question:
  content: "新项目在 React 与 Vue 之间该如何选择？"
  context:
    project_type: "Web 应用程序"
    team_size: 5
  sage_count: null
  status: pending
```

### MAGI 的角色设计

```yaml
consultation:
  question: "React vs Vue?"
  sage_count: 5
  roles:
    sage1:
      persona: "资深前端工程师"
      perspective: "技术专业性"
    sage2:
      persona: "QA 工程师"
      perspective: "质量与可测试性"
    sage3:
      persona: "新手用户"
      perspective: "学习曲线"
    sage4:
      persona: "批判者"
      perspective: "风险与弱点"
    sage5:
      persona: "招聘负责人"
      perspective: "招聘与开发者体验"
```

### 贤者们的意见

- **sage1**（技术）：推荐 React（TypeScript 集成、生态系统）
- **sage2**（QA）：推荐 React（测试工具丰富）
- **sage3**（新手）：推荐 Vue（学习曲线平缓）
- **sage4**（批判者）：推荐 React（Vue 的企业级案例较少）
- **sage5**（招聘）：推荐 React（在招聘市场上更有优势）

### 统合回答

```yaml
answer:
  summary: "【结论】推荐 React（5 票中 4 票）"
  magi_votes:
    react: 4
    vue: 1
  detailed_synthesis: |
    ## 结论
    推荐 React。5 人中有 4 人推荐 React。

    ## 多数意见：推荐 React
    - 技术优势：TypeScript 集成、生态系统
    - 质量保证：测试工具丰富
    - 招聘优势：在招聘市场上更有利

    ## 少数意见：推荐 Vue
    - 学习曲线：Vue 对新手更友好
    - 注意：如果团队内新手较多，这个视角很重要

    ## 建议行动
    1. 选择 React
    2. 完善面向新手的入门引导资料
    3. 3 个月后重新评估团队的熟练程度
  action_items:
    - "选择 React"
    - "制作面向新手的入门引导资料"
    - "3 个月后重新评估熟练程度"
```

---

## 配置

### 语言设置

在 `config/settings.yaml` 中更改语言：

```yaml
language: ja  # ja（日语）、en（英语）、es（西班牙语）等
```

- **ja**：智能体输出仅使用模板化的日语系统用语（如「了解しました」「確認しました」）
- **其他**：模板化的日语系统用语 + 目标语言的对照翻译

> 该设置只影响 **智能体的回复输出语言**（系统用语是否附带目标语言翻译），与文档语言无关。本 README 为简体中文，但系统默认仍为 `language: ja`。

### Shell 设置

```yaml
shell: bash  # bash 或 zsh
```

---

## 故障排查

### tmux 会话无法启动

```bash
# 检查已有会话
tmux ls

# 强制结束
tmux kill-session -t nerv
```

### Claude Code 无法启动

```bash
# 确认是否已安装 Claude Code CLI
which claude

# 未安装时
npm install -g @anthropic-ai/claude-code
```

### send-keys 无法送达

- 确认是否分成了两次 Bash 调用
- 确认 MAGI / 贤者 是否正在处理中（busy）
- 报告文件本身已正确写入，可手动确认

---

## 架构详情

详情请参阅 `CLAUDE.md`。

- 通信协议
- YAML 文件结构
- 压缩（compaction）恢复流程
- 设计哲学

---

## 致谢

本项目受到 [multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun) 的启发而创建。

参考了其多智能体通信协议（YAML + tmux send-keys）的想法与设计思想。

---

## 许可证

MIT License - 详见 [LICENSE](LICENSE)。

---

## 版本

- v1.0.0 (2026-02-02)：首次发布
- 文档更新：README 简体中文版（术语统一为 MAGI / 贤者 / 附加（attach）/ 智能体；贤者人数按实现修正为 3-7 位）

---

## 问题反馈

问题与 Bug 报告请提交至 GitHub Issues。

---

🔷 **MAGI SYSTEM - 用于更优决策的集体智慧** (Collective Intelligence for Better Decisions)
