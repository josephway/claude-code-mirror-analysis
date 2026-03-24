# Mirror Analysis Skill

> **逆向思维 · 红队测试 · 投资决策校准**

## 简介

Mirror Analysis 是一个用于 Claude Code 的 Skill，激活镜像思维模式，对给定的投资论点、市场观点或金融决策进行系统性"红队测试"（Red Teaming）。

**核心原则**：假设你的论点是错的，然后找出原因。

## 安装

将 `SKILL.md` 复制到你的 Claude Code skills 目录：

```bash
mkdir -p ~/.claude/skills/mirror-analysis
cp SKILL.md ~/.claude/skills/mirror-analysis/
```

## 触发方式

| 触发词 | 示例 |
|--------|------|
| `镜像分析` | "对宁德时代做镜像分析" |
| `逆向分析` | "逆向分析我的通胀观点" |
| `Red Team` | "Red team 这个配置" |
| `事前验尸` | "给我的组合做个事前验尸" |
| `找漏洞` | "帮我在这个论点里找漏洞" |

## 五阶段分析框架

```
Phase 1: 识别共识 (Identify the Consensus)
    └── 明确核心论点与关键假设

Phase 2: 逻辑翻转 (Invert the Logic)
    └── 假设结论错误，生成反向场景

Phase 3: 事前验尸 (Pre-Mortem Analysis)
    └── 从失败的未来回溯致命原因

Phase 4: 笨蛋测试 (The "Idiot" Test)
    └── 检验交易对手的智慧与信息优势

Phase 5: 镜像校准 (Mirror Calibration)
    └── 综合评估，调整策略
```

## 输出格式

### 镜像视角对比表

| 原假设 (Thesis) | 镜像视角 (Anti-Thesis) | 破坏性因子 (Bust Factor) | 预警信号 (Warning Sign) |
|----------------|----------------------|-------------------------|----------------------|
| ...            | ...                   | 高/中/低                 | 具体指标              |

### 事前验尸报告

```markdown
## 事前验尸报告 (12个月视角)

**假设损失**: -XX%

**最可能致命原因**:
1. ...
2. ...

**早期预警信号**:
- [ ] 信号A: 当前值 vs 阈值
- [ ] 信号B: 当前值 vs 阈值

**风控建议**:
- 仓位上限: XX%
- 止损位: -XX%
- 熔断条件: [具体触发条件]
```

## 示例

### 个股逆向分析

```
User: 对宁德时代做镜像分析，当前看好新能源赛道

Claude:
[执行 Phase 1-5，输出完整的镜像分析报告]
```

### 宏观观点压力测试

```
User: 我的观点是"美联储今年不会降息"，帮我找漏洞

Claude:
[识别共识 → 翻转逻辑 → 事前验尸 → 笨蛋测试 → 校准建议]
```

### 组合配置的逆向审视

```
User: 用红队测试审视我当前的股债 60/40 配置

Claude:
[分析 60/40 的隐含假设 → 攻击相关性稳定假设 → 压力测试极端场景]
```

## 相关概念

- **Second-Level Thinking** (Howard Marks)
- **Inversion** (Charlie Munger / Jacobi)
- **Red Team Analysis** (军事/情报领域)
- **Pre-Mortem** (Gary Klein)
- **Contrarian Investing** (David Dreman)

## 许可证

MIT License

---

*Created: 2026-03-24*
