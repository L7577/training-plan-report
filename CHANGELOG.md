# Changelog

## [1.0.0] — 2026-06-22

### Initial Release

- **6-module NSCA CSCS framework**: athlete profile → needs analysis → exercise prescription → training methods → periodization → monitoring
- **Periodization decision engine**: auto-selects Linear / Weekly Undulating / DUP / Block based on athlete level + season phase
- **8-sport knowledge base**: basketball, volleyball, soccer, sprint, rugby, swimming, combat, distance running
- **Sport × Exercise Matrix**: sport-specific exercise recommendations with injury risk profiles
- **Load-goal mapping**: NSCA-standard %1RM, reps, sets, rest intervals for strength endurance / hypertrophy / max strength / power (ballistic + strength-power)
- **3 mesocycle training tables**: 12-week progressive overload with weekly undulating periodization and deload weeks (Bell et al. 2025, NSCA SCJ)
- **RAMP warm-up protocol**: Raise → Activate+Mobilize → Potentiate
- **Injury prevention matrix**: sport-typical risks → prevention strategies → monitoring metrics
- **Monitoring panel**: 7+ indicators with thresholds, assessment frequencies, and adjustment actions
- **Competition week schedule**: day-by-day tapering guide for fight week / game week
- **Self-contained HTML output**: zero external dependencies, embedded print-to-PDF CSS
- **3 input modes**: interactive Q&A (6-round progressive), text parsing (chat/email/profile), hybrid (partial info + targeted follow-up)
- **Chinese/English bilingual**: full Chinese output with English NSCA terminology
