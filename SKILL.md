---
name: interaction-design
description: "微交互与动效设计：按钮/开关/加载/空态/错误反馈的过渡与状态，何时用多长、怎么做到无障碍。用户说「按钮点下去没反馈」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# interaction-design（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：给交互加细节打磨
- **用**：做加载、空态、成功/失败反馈
- **用**：做按钮 hover/press 微交互
- **不用**：整页视觉体系（用 visual-design-foundations）
- **不用**：布局响应式（用 responsive-design）

## 怎么做

1. 定反馈目的：告知状态、引导下一步还是防错。
2. 给每个状态设计：默认 / 悬停 / 按下 / 加载 / 成功 / 失败 / 禁用。
3. 给时长与缓动：小反馈 100–200ms，大转场 200–400ms，尽量用 ease-out。
4. 考虑减少动态效果、键盘焦点可见与屏幕阅读器提示。

## 规则

- 动效服务于状态传达，不做纯装饰。
- 时长别长到让人等。
- 键盘可达、焦点可见。
