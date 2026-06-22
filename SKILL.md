---
name: training-plan-report
description: >
  Generate NSCA-standard strength & conditioning training plan reports as
  self-contained HTML files with embedded print-to-PDF CSS. Use this skill
  whenever the user wants to create a physical training plan, strength &
  conditioning report, periodized workout program, athlete performance plan,
  or training template. Triggers on mentions of training plans, 体能训练,
  训练计划, periodization, exercise prescription, athlete conditioning, or
  when the user provides athlete data and asks for a training report.
---

# Training Plan Report Generator

Generate self-contained HTML training plan documents. Open in any browser to
view, Ctrl+P to export A4 PDF. Before generating, read `Template.html` to
confirm the current placeholder list.

## Workflow

1. **Detect** input mode — interactive Q&A / text dump parsing / hybrid
2. **Collect** complete athlete data
3. **Read** `Template.html` — confirm placeholder names and table structures
4. **Decide** periodization model — default to undulating (see decision table)
5. **Generate** HTML for each placeholder — prefer tables over text
6. **Build** 3 mesocycle training tables
7. **Assemble** by replacing each `{{PLACEHOLDER}}` in Template.html
8. **Check** against the checklist

## Input Modes

Three modes, auto-detected from how the user starts:

| Mode | Trigger | First Response |
|------|---------|---------------|
| **交互式采访** | "帮我做训练计划" (no details) | 6-round progressive Q&A, 2–3 questions per turn |
| **文本解析** | User pastes chat/email/profile text | Extract → one-line summary → confirm → generate |
| **混合模式** | Partial info provided | Acknowledge known → ask only missing 1–3 items |

**Mode 1 question sequence:** demographics → sport/position → season phase →
training background + status → test data + goals → injury history → confirm.

**Mode 2 extraction patterns:** match Chinese/English keywords for
demographics, sport names, positions, season phases, status levels, numerical
values (kg/cm/reps), injury mentions, goal verbs (提高/改善/发展).

**Mode 3 priority order:** sport+position > season > goals > test data >
training frequency > injury history.

## Content Principle: Tables Over Text

**Default to tables whenever comparing multiple items, parameters, or phases.**
A table lets the reader scan and compare in seconds. Use `<ul>` cards only for
truly unstructured content (goals, background narrative, notes).

### `{{NEEDS_OVERVIEW}}` — Two comprehensive tables

Replace 4 separate cards with 2 structured tables:

```html
<h3>运动专项需求分析</h3>
<table class="needs-table">
  <thead><tr><th>维度</th><th>分析</th></tr></thead>
  <tbody>
    <tr><td>动作模式</td><td>跳跃、冲刺、变向、对抗——以垂直爆发力和多方向移动为主</td></tr>
    <tr><td>能量系统</td><td><strong>磷酸原（主导）</strong>—跳跃和短冲刺；<strong>糖酵解</strong>—重复高强度回合；有氧—间歇恢复</td></tr>
    <tr><td>主要肌群</td><td>下肢（股四头肌、臀大肌）—弹跳驱动；核心（腹横肌、竖脊肌）—空中对抗；上肢（三角肌、胸大肌）—篮板争抢</td></tr>
    <tr><td>专项要求</td><td>强调垂直爆发力、多方向敏捷性、核心抗旋稳定性</td></tr>
  </tbody>
</table>

<h3>损伤风险评估</h3>
<table class="injury-table">
  <thead><tr><th>部位</th><th>风险类型</th><th>预防策略</th><th>监控指标</th></tr></thead>
  <tbody>
    <tr><td>膝关节</td><td>ACL 扭伤（落地/变向）</td><td>腘绳肌离心强化、落地力学训练、单腿稳定性</td><td>单腿跳距离对称性</td></tr>
    <tr><td>踝关节</td><td>内翻扭伤（变向/落地踩脚）</td><td>本体感觉训练、4向弹力带、单腿平衡</td><td>星形偏移平衡测试</td></tr>
    <tr><td>肩关节</td><td>撞击综合征（ overhead 动作）</td><td>肩袖强化（内外旋）、YTWL、胸椎灵活性</td><td>肩痛 VAS、内外旋力量比</td></tr>
  </tbody>
</table>
```

If no injury history, still list 2–3 sport-typical risks. If specific injury
exists, add a row with `<strong>` highlighting and more detailed prevention.

### `{{EXERCISE_OVERVIEW}}` — One categorized table

Replace separate primary/auxiliary lists with a single table:

```html
<table class="exercise-table">
  <thead><tr><th>分类</th><th>练习</th><th>类型</th><th>训练目的</th></tr></thead>
  <tbody>
    <tr class="cat-header"><td colspan="4">主要练习（多关节复合动作）</td></tr>
    <tr><td>爆发力</td><td>高翻<sup>a</sup></td><td>奥林匹克举</td><td>全身爆发力，三关节伸展，直接转化为跳跃和冲刺</td></tr>
    <tr><td>下肢推</td><td>颈后深蹲</td><td>复合</td><td>基础下肢力量，Scrum/篮板/起跳驱动力</td></tr>
    <tr><td>下肢拉</td><td>罗马尼亚硬拉</td><td>复合</td><td>后侧链力量，髋伸展爆发，腘绳肌离心负荷</td></tr>
    <tr><td>上肢推</td><td>卧推</td><td>复合</td><td>上肢对抗力量，maul/hand-off/卡位</td></tr>
    <tr><td>上肢拉</td><td>负重引体向上</td><td>复合</td><td>上肢拉力量，jackal/tackle抓握/游泳划水</td></tr>
    <tr class="cat-header"><td colspan="4">辅助练习（孤立/预防/纠正）</td></tr>
    <tr><td>肩部 prehab</td><td>肩袖外旋 + YTWL</td><td>孤立</td><td>肩关节动态稳定性，预防脱臼/撞击复发</td></tr>
    <tr><td>腘绳肌</td><td>北欧落腘绳肌</td><td>离心</td><td>腘绳肌离心力量，ACL 损伤预防</td></tr>
    <tr><td>核心</td><td>Pallof 抗旋推举</td><td>抗旋</td><td>核心抗旋稳定性，碰撞/变向时保护脊柱</td></tr>
  </tbody>
</table>
<p class="footnote"><sup>a</sup> 爆发力练习，关注动作速度和发力率（RFD）</p>
```

Categories map to NSCA movement patterns: 爆发力 / 下肢推 / 下肢拉 / 上肢推 /
上肢拉 / 专项 / 核心 / 损伤预防. Use `<tr class="cat-header">` for section
dividers. Each exercise row must state purpose in the sport context.

### `{{METHOD_OVERVIEW}}` — One comprehensive parameter table

Replace 7 separate cards with one table + supporting content:

```html
<h3>负荷参数总览</h3>
<table class="param-table">
  <thead><tr><th>训练目标</th><th>%1RM</th><th>重复次数</th><th>组数</th><th>休息</th><th>专项应用</th></tr></thead>
  <tbody>
    <tr><td>最大力量</td><td>80–95%</td><td>2–6</td><td>3–5</td><td>2–5 min</td><td>深蹲 130–145kg（Session A 重训日）</td></tr>
    <tr><td>爆发力（strength-power）</td><td>75–90%</td><td>1–5</td><td>3–5</td><td>2–5 min</td><td>高翻 80–90kg（关注动作速度）</td></tr>
    <tr><td>肌肥大/力量耐力</td><td>67–85%</td><td>6–12</td><td>3–4</td><td>30–90s</td><td>辅助练习，RDL 100–120kg</td></tr>
    <tr><td>预防/康复</td><td>—</td><td>8–15</td><td>2–3</td><td>30–60s</td><td>肩袖外旋、YTWL、北欧落（RPE 7–8）</td></tr>
  </tbody>
</table>

<h3>中周期进阶概览</h3>
<table class="progress-table">
  <thead><tr><th>中周期</th><th>周数</th><th>强度趋势</th><th>容量趋势</th><th>训练焦点</th></tr></thead>
  <tbody>
    <tr><td>第1中周期</td><td>1–4</td><td>80→87.5%</td><td>中高（4组×4–6次）</td><td>力量基础 + 工作能力</td></tr>
    <tr><td>第2中周期</td><td>5–8</td><td>82.5→90%</td><td>中（3–4组×3–5次）</td><td>最大力量发展</td></tr>
    <tr><td>第3中周期</td><td>9–12</td><td>85→92.5%</td><td>低中（3组×2–4次）</td><td>爆发力转化</td></tr>
  </tbody>
</table>
<p class="footnote">每中周期第 4 周为减量周（负荷 60–70%，组数减 40–60%）。正式组前完成 RAMP 热身。</p>
```

The `专项应用` column must contain concrete exercise + kg when 1RM data exists.

### `{{PERIOD_OVERVIEW}}` — Three overview tables

Replace 4 separate cards with 3 structured tables:

```html
<h3>年度周期化概览</h3>
<table class="overview-table">
  <thead><tr><th>阶段</th><th>周数</th><th>核心目标</th><th>训练频率</th><th>强度区间</th><th>周期模型</th></tr></thead>
  <tbody>
    <tr><td>准备期</td><td>1–8</td><td>建立基础力量和肌肉耐力</td><td>4×/周</td><td>65–80% 1RM</td><td>波动（周内重/轻交替）</td></tr>
    <tr><td><strong>比赛期 ← 当前</strong></td><td>9–28</td><td>保持力量，发展爆发力</td><td>2–3×/周</td><td>80–90% 1RM</td><td><strong>DUP（日波动）</strong></td></tr>
    <tr><td>过渡期</td><td>29–32</td><td>主动恢复，损伤修复</td><td>1–2×/周</td><td>50–65% 1RM</td><td>非结构化</td></tr>
  </tbody>
</table>

<h3>周训练结构（DUP 波动模式）</h3>
<table class="micro-table">
  <thead><tr><th>日期</th><th>Session</th><th>焦点</th><th>动作流程</th><th>强度</th><th>RPE</th></tr></thead>
  <tbody>
    <tr><td>周一</td><td>Session C（可选）</td><td>轻量恢复/技术</td><td>动态热身 → 技术练习 → 核心 → 拉伸</td><td>60–70%</td><td>4–5</td></tr>
    <tr><td>周三</td><td><strong>Session A（重训日）</strong></td><td>最大力量</td><td>高翻 → 深蹲 → 卧推 → 引体 → 专项 → 核心</td><td>80–90%</td><td>7–8.5</td></tr>
    <tr><td>周五</td><td><strong>Session B（爆发日）</strong></td><td>爆发力 + 辅助</td><td>借力推举 → RDL → 辅助练习 → 肩袖 → 核心</td><td>75–85%</td><td>6–7.5</td></tr>
  </tbody>
</table>
<p class="footnote">赛前 48h 不安排下肢重训。比赛周 Session C 取消。</p>
```

### `{{MONITOR_PANEL}}` — Combined monitoring table

```html
<h3>监控与评估</h3>
<table class="monitor-table">
  <thead><tr><th>监控指标</th><th>评估频率</th><th>阈值</th><th>调整措施</th></tr></thead>
  <tbody>
    <tr><td>晨脉</td><td>每日</td><td>↑ &gt;10% 持续 3 天</td><td>额外休息日，训练量减 20%</td></tr>
    <tr><td>反纵跳 (CMJ)</td><td>每周 2×</td><td>↓ &gt;5% 持续 2 周</td><td>进入减量周</td></tr>
    <tr><td>关键力量 3RM</td><td>每 6 周</td><td>↓ &gt;5%</td><td>延长当前中周期 2 周</td></tr>
    <tr><td>[损伤部位] VAS</td><td>每次训练</td><td>&gt;3/10</td><td>暂停相关动作，增加 prehab</td></tr>
    <tr><td>睡眠质量</td><td>每日</td><td>&lt;3/5 持续 3 天</td><td>训练量减 20%，增加恢复日</td></tr>
    <tr><td>RPE 均值</td><td>每次训练</td><td>&gt;8.5 持续 2 周</td><td>下调负荷 5–10%</td></tr>
    <tr><td>Yo-Yo IR2 / 专项测试</td><td>每 4 周</td><td>↓ &gt;1 level</td><td>增加条件性训练密度</td></tr>
  </tbody>
</table>
```

## Periodization: Undulating by Default

NSCA evidence shows undulating models produce superior strength gains in
trained populations. **Default to undulating. Linear is the exception.**

| Level | Season | Model | Rationale |
|-------|--------|-------|-----------|
| 初级 (<1 year) | Off-season | Linear | Only case for linear — need predictable progression |
| 初级 | In-season | Weekly Undulating | Competition weeks need variable loading |
| 中级 | Any | **Weekly Undulating** | Rotate hypertrophy→strength→power each week |
| 高级 | In-season | **DUP (Daily Undulating)** | Heavy/power/light within each week |
| 高级 | Off-season | **Block** | Concentrated loading: accumulation→transmutation→realization |
| 精英 | Any | **Block** | Specialized blocks of 2–4 weeks per quality |

### DUP Weekly Template (most common for teams/advanced)

| Day | Focus | Load | Reps | RPE |
|-----|-------|------|------|-----|
| Day 1 (e.g. Wed) | Heavy/Strength | 80–90% 1RM | 3–5 | 7–8.5 |
| Day 2 (e.g. Thu) | Power/Explosive | 75–85% 1RM | 3–5 | 6–7.5 |
| Day 3 (e.g. Mon, optional) | Light/Recovery | 60–70% 1RM | 8–12 | 4–6 |

### Weekly Undulating Template (intermediate, in-season)

| Week | Focus | Load | Volume |
|------|-------|------|--------|
| Week 1 | Hypertrophy/Endurance | 67–75% | High (4–5 sets × 8–12) |
| Week 2 | Strength | 80–88% | Moderate (3–4 sets × 4–6) |
| Week 3 | Power | 75–85% | Low (3 sets × 2–5) |
| Week 4 | Deload | 60–70% | Reduced 40–60% |

### Deload Design (Bell et al. 2025, NSCA SCJ)

Every 4th week: reduce volume 40–60%, reduce intensity ~10% from peak,
keep frequency unchanged, RPE target 5–6. Main lifts stay, accessory
reduced or removed. Rationale: mitigate fatigue while maintaining
neuromuscular adaptation.

## Training Table Rules

3 mesocycle blocks, each with `table-title` + `<table class="training-table">`:

```
Session structure per block (5–7 rows per session):
  1. Olympic lift / explosive variant (<sup>a</sup>)
  2. Primary compound (heaviest load)
  3. Second compound (alternate push/pull from #2)
  4. Third compound or specialty (neck, rotation, carry)
  5. Core AMRAP (colspan="8" row)

Load format: XX% XRM (match RM to reps), Olympic lifts always 1RM.
Progression: W1→W3 +2.5–5%/week, W4 deload 60–70%, W5 restart ~W2 level.
Intensity slope: Meso1 entry 80% → Meso2 entry 82.5% → Meso3 entry 85%.
```

## NSCA Reference

### Load-Goal Mapping

| Goal | %1RM | Reps | Sets | Rest |
|------|------|------|------|------|
| Strength endurance | 50–75% | 8–20 | 3–6 | ≤30s |
| Hypertrophy | 67–85% | 6–12 | 3–6 | 30–90s |
| Max strength | 80–95% | 2–6 | 2–6 | 2–5 min |
| Power (ballistic) | 30–60% | 3–5 | 3–5 | 2–5 min |
| Power (strength-power) | 75–90% | 1–5 | 3–5 | 2–5 min |

When 1RM exists: compute `1RM × target% = working weight` (e.g. 160kg × 85% ≈ 136kg).

### Sport × Exercise Matrix

| Sport | Energy | Key Exercises | Injury Risks |
|-------|--------|---------------|--------------|
| Basketball | Phos+Glyco | Clean, squat, push press, RDL | Knee (ACL), ankle |
| Volleyball | Phos | Clean, squat, overhead press | Shoulder, patellar |
| Soccer | Glyco+Aerobic | Squat, RDL, split squat, Nordic | Hamstring, ankle, groin |
| Sprint | Phos | Clean, squat, hip thrust, RDL | Hamstring (eccentric) |
| Rugby | Glyco+Phos | Squat, bench, clean, RDL, neck | Shoulder (AC), hamstring |
| Swimming | Aerobic+Glyco | Pull-up, row, core rotation | Shoulder (impingement) |
| Combat | Glyco | Olympic lifts, bodyweight, core | Hand, knee, face |
| Distance run | Aerobic | Single-leg, circuit, core | Tibial stress, IT band |

### RAMP Warm-Up

Mention in `{{PROGRAM_NOTES}}`: Raise (5min cardio) → Activate+Mobilize
(5min dynamic) → Potentiate (specific warm-up sets at 50→60→70→80% working
weight). Not listed in training tables — only working sets appear.

### RPE Scale
0: none | 2–3: very light | 4–5: moderate | 6–7: somewhat hard (target)
| 8–9: very hard | 10: maximal

## Missing Data

| Missing | Action |
|---------|--------|
| No test data | "无可用测试数据，建议训练前完成基线评估" + list recommended tests |
| No injury history | "无既往损伤" + list sport-typical risks |
| No frequency | Default: off-season 4×, in-season 2–3× |
| Unclear goals | Infer from sport+position via Sport×Exercise matrix |
| Vague sport | Ask — don't guess |

## Checklist

- [ ] ~25 placeholders all replaced
- [ ] `{{NEEDS_OVERVIEW}}` uses `needs-table` + `injury-table` (2 tables, not 6 cards)
- [ ] `{{EXERCISE_OVERVIEW}}` uses `exercise-table` with `cat-header` row dividers
- [ ] `{{METHOD_OVERVIEW}}` uses `param-table` + `progress-table` with concrete kg
- [ ] `{{PERIOD_OVERVIEW}}` uses `overview-table` + `micro-table` (3 tables)
- [ ] Periodization model is undulating unless athlete is 初级+off-season
- [ ] DUP or Weekly Undulating template shown in micro table
- [ ] `{{MONITOR_PANEL}}` uses 7-row `monitor-table` with frequency column
- [ ] 3 mesocycle training tables with W4 deload visible
- [ ] Concrete kg in param table when 1RM data exists
- [ ] `<sup>a</sup>` on all explosive exercises
- [ ] RAMP warm-up described in program notes
- [ ] Injury prevention exercises match risk assessment table
- [ ] No external CSS/JS
- [ ] Filename: `<sport>-<position>-<season>-training-plan.html`
