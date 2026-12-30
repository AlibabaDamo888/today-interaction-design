# today-interaction-design

```yaml
skill: interaction-design
repo: https://github.com/AlibabaDamo888/today-interaction-design
for: Today (todayai.cn) local skill
category: design
what: "微交互与动效设计：按钮/开关/加载/空态/错误反馈的过渡与状态，何时用多长、怎么做到无障碍。"
use_when:
  - "给交互加细节打磨"
  - "做加载、空态、成功/失败反馈"
  - "做按钮 hover/press 微交互"
not_for:
  - "整页视觉体系（用 visual-design-foundations）"
  - "布局响应式（用 responsive-design）"
triggers:
  - "按钮点下去没反馈"
  - "加载状态怎么设计"
  - "交互动效怎么做"
  - "微交互细节"
skill_path: ~/.today/skills/user/interaction-design/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-interaction-design.git ~/.today/skills/user/interaction-design
commands:
  - "读 references/upstream-skill.md 的完整流程（wshobson/agents）"
input: "组件或流程描述"
output: "状态表 + 交互与动效方案"
runtime: "纯提示词"
upstream: https://github.com/wshobson/agents
upstream_stars: "44205"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wshobson/agents](https://github.com/wshobson/agents)（2026-12-28：44205 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-interaction-design.git ~/.today/skills/user/interaction-design
```

「帮我给这个提交按钮加全套状态和反馈」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/animation-libraries.md
references/microinteraction-patterns.md
references/scroll-animations.md
references/upstream-skill.md
```

## 致谢

- 上游：[wshobson/agents](https://github.com/wshobson/agents)

## 许可证

MIT，见 `LICENSE`。
