# Training Plan Report Generator / 体能训练计划报告生成器

[English](#english) | [中文](#中文)

---

## English

A Claude Code skill that generates NSCA-standard strength & conditioning training plans as self-contained HTML files. Open in any browser, `Ctrl+P` to export A4 PDF.

### Installation

```bash
# Clone into your project's .claude/skills/
cd your-project
git clone https://github.com/L7577/training-plan-report.git .claude/skills/training-plan-report/

# Or clone elsewhere and symlink
git clone https://github.com/L7577/training-plan-report.git ~/claude-skills/training-plan-report/
ln -s ~/claude-skills/training-plan-report/ .claude/skills/training-plan-report
```

Claude Code auto-discovers skills under `.claude/skills/`.

### Updating

```bash
cd .claude/skills/training-plan-report/
git pull origin main
```

If you've customized `Template.html` or `SKILL.md` locally, stash first to avoid conflicts:

```bash
cd .claude/skills/training-plan-report/
git stash
git pull origin main
git stash pop   # resolve conflicts manually if any
```

Check [CHANGELOG.md](CHANGELOG.md) to see what changed between versions.

### Usage

In Claude Code, type `/training-plan-report` followed by athlete info:

```
/training-plan-report Male, 22yo, 188cm, 82kg, basketball center, in-season,
advanced. Squat 120kg, bench 85kg. Goal: vertical jump & contact power.
History: right shoulder dislocation.
```

Three input modes, auto-detected:

| Mode | Trigger | Best For |
|------|---------|----------|
| **Interactive Q&A** | "make me a training plan" with no details | Not sure what to provide |
| **Text Parsing** | Paste chat logs / athlete profiles | Have existing data |
| **Hybrid** | Partial info provided | Missing 1–3 items, auto-asks |

### Output Modules

1. Athlete Profile — info grid + background + goals
2. Needs Analysis — sport demands table + injury risk assessment
3. Exercise Prescription — categorized exercise table + weekly schedule
4. Training Methods — load parameters + mesocycle progression
5. Periodization — annual overview + microcycle structure + undulating logic
6. Monitoring — baseline tests + threshold-based monitoring panel
7. 3 Mesocycle Training Tables — 12-week progressive overload with deload weeks
8. Competition Week Schedule + Program Notes (RAMP warm-up, etc.)

### Features

| Feature | Detail |
|---------|--------|
| NSCA CSCS Framework | 6 modules: profile → needs → exercises → methods → periodization → monitoring |
| 8-Sport Knowledge Base | Basketball, volleyball, soccer, sprint, rugby, swimming, combat, distance running |
| Auto Periodization | Linear / Weekly Undulating / DUP / Block based on level + season |
| Load Calculation | 1RM → concrete kg values and % ranges |
| Deload Design | Bell et al. 2025: volume −40–60%, intensity −10% |
| Injury Prevention Matrix | Sport risks → strategies → monitoring metrics |
| RAMP Warm-Up | Raise → Activate+Mobilize → Potentiate |
| Zero Dependencies | Single HTML file, embedded CSS |
| A4 Print Optimized | `@media print` with auto font/margin/pagination |

### Customization

- **Template styles** — edit `<style>` block in `Template.html`; CSS variables in `:root`
- **Skill behavior** — edit `SKILL.md`: periodization tables, sport×exercise matrix, load-goal mapping, checklist

### FAQ

**Q: Sport not in the 8-category list?** A: Skill picks the closest match (handball→basketball, field hockey→soccer). You can also specify manually.

**Q: No test data?** A: Auto-annotates "no data available" and lists recommended baseline tests.

**Q: Tables overflow when printing?** A: Adjust `table { font-size }` in `Template.html`'s `@media print` block.

### License

MIT

---

## 中文

基于 NSCA CSCS 体系的 Claude Code 技能，自动生成自包含 HTML 体能训练计划报告。浏览器打开即看，`Ctrl+P` 导出 A4 PDF。

### 安装

```bash
# 克隆到项目的 .claude/skills/ 目录
cd your-project
git clone https://github.com/L7577/training-plan-report.git .claude/skills/training-plan-report/

# 或者克隆到任意位置，软链接
git clone https://github.com/L7577/training-plan-report.git ~/claude-skills/training-plan-report/
ln -s ~/claude-skills/training-plan-report/ .claude/skills/training-plan-report
```

Claude Code 会自动发现 `.claude/skills/` 下的技能。

### 更新

```bash
cd .claude/skills/training-plan-report/
git pull origin main
```

如果你自定义过 `Template.html` 或 `SKILL.md`，先暂存本地改动避免冲突：

```bash
cd .claude/skills/training-plan-report/
git stash
git pull origin main
git stash pop   # 手动处理冲突（如有）
```

查看 [CHANGELOG.md](CHANGELOG.md) 了解版本间的变更内容。

### 使用

在 Claude Code 中，`/training-plan-report` 后跟运动员信息：

```
/training-plan-report 男，22岁，188cm，82kg，篮球中锋，赛季中，高级水平。
深蹲120kg，卧推85kg。目标提升弹跳和对抗。右肩曾脱臼需注意。
```

三种输入模式，自动切换：

| 模式 | 触发方式 | 适合场景 |
|------|---------|---------|
| **交互式采访** | 只说"帮我做训练计划"，不提供细节 | 不确定要提供什么信息 |
| **文本解析** | 粘贴聊天记录、邮件、队员档案 | 手头有现成资料 |
| **混合模式** | 提供部分信息 | 缺 1–3 项自动追问 |

### 输出模块

1. 运动员档案 — 信息网格 + 训练背景 + 目标
2. 需求分析 — 运动专项需求表 + 损伤风险评估表
3. 练习方案 — 分类练习总览表 + 周训练安排
4. 训练方法 — 负荷参数总览 + 中周期进阶表
5. 周期化计划 — 年度概览 + 周训练结构 + 周波动逻辑
6. 评估与监控 — 基线测试 + 阈值监控面板
7. 3 个中周期训练表格 — 12 周渐进负荷，含减量周
8. 比赛周赛程 + 计划注释（RAMP 热身等）

### 特性

| 特性 | 说明 |
|------|------|
| NSCA CSCS 框架 | 6 模块：档案→需求→练习→方法→周期化→监控 |
| 8 类运动知识库 | 篮球/排球/足球/短跑/橄榄球/游泳/格斗/长跑 |
| 周期化自动决策 | 根据级别 + 赛季自动选 Linear/Weekly Undulating/DUP/Block |
| 负荷计算 | 1RM → 具体 kg 值和百分比范围 |
| 减量周设计 | Bell et al. 2025 标准：量减 40–60%，强度 -10% |
| 损伤预防矩阵 | 运动典型风险 → 预防策略 → 监控指标 |
| RAMP 热身协议 | Raise → Activate+Mobilize → Potentiate |
| 零依赖 | 单 HTML 文件，内嵌 CSS，无外部资源 |
| A4 打印优化 | `@media print` 内嵌，字号/边距/分页自动适配 |

### 自定义

- **模板样式** — 编辑 `Template.html` 的 `<style>` 块，CSS 变量在 `:root` 中
- **技能行为** — 编辑 `SKILL.md`：周期化决策表、运动×练习矩阵、负荷-目标映射、检查清单

### 常见问题

**Q: 运动项目不在 8 类列表中？** A: 技能会选择最接近的运动类型（手球→篮球，曲棍球→足球），也可手动指定。

**Q: 没有测试数据？** A: 自动标注"无可用测试数据"并列出建议的基线测试。

**Q: 表格打印溢出？** A: 在 Template.html 的 `@media print` 块中调小 `table { font-size }`。

### 许可

MIT
