# today-language-learning-plan

```yaml
skill: language-learning-plan
repo: https://github.com/AlibabaDamo888/today-language-learning-plan
for: Today (todayai.cn) local skill
category: learning
what: "围绕用途（旅行/日常对话/工作/考试）和起点，给一份分阶段的语言学习计划：先学最常用的 300–800 词与核心句型、口语从第一周开始、每周节奏与复习方式。"
use_when:
  - "想学/重拾一门外语不知从哪开始"
  - "计划很宏大坚持不了要一份能落地的"
  - "有明确目标（三个月后去旅行、明年考级）"
not_for:
  - "考试大纲逐题复习（exam-ready）"
  - "打卡/进度追踪（多邻国之类）"
triggers:
  - "帮我排一个学英语的计划"
  - "我想重学日语怎么安排"
  - "三个月够不够日常对话"
skill_path: ~/.today/skills/user/language-learning-plan/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-language-learning-plan.git ~/.today/skills/user/language-learning-plan
commands:
  - "读 references/upstream-skill.md 的框架与输出格式"
input: "目标语言、用途、当前水平、每天/每周能花的时间、期限（可选）"
output: "目标与差距判断 → 优先学习内容 → 每周节奏表 → 复习方式 → 里程碑与诚实的时间预期"
runtime: "纯提示词"
upstream: https://github.com/mohitagw15856/pm-claude-skills
upstream_stars: "1,739"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)（2026-12-28：1,739 ★ · MIT）。

上游强调「别一开始钻冷门语法、别囤 App 打卡代替开口」；Today 版把「跟读/自言自语/找搭子」列为零成本开口方式。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-language-learning-plan.git ~/.today/skills/user/language-learning-plan
```

说清楚语言、用途和每天能花多少时间（如 30 分钟），计划才准；没说就默认「日常对话，每周 5 天 × 30 分钟」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无需脚本。已核对 YAML 摘要可解析、技能已装入 `~/.today/skills/user/language-learning-plan/`。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
  upstream-skill.md
```

## 致谢

- 上游：[mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)

## 许可证

MIT，见 `LICENSE`。
