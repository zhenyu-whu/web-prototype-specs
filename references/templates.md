# Web Prototype Specs Templates

Use these templates when creating or normalizing `docs/prototype/` artifacts. Unless the user asks otherwise, write the generated document body in Chinese while keeping file paths, route paths, state IDs, scene IDs, component names, and code identifiers in English.

## README.md

```md
# Prototype Specs

## 事实源
- PRD: ...
- 架构文档: ...
- 已确认设计输入: ...

## 阅读顺序
1. 先看 `00-control-sheet.md`。
2. 再看 `01-flow-contracts.md`，理解核心生命周期与路由归属。
3. 需要实现或评审某个界面时，看对应的 `pages/` 和 `objects/` 规格。
4. `system/` 只用于共享词汇、tokens 与 scene ID。
5. `decisions/` 用于查看决策原因和被拒绝方案。
```

## 00-control-sheet.md

```md
# Prototype Control Sheet

## 范围
页面:
- ...

对象:
- ...

流程:
- ...

不做:
- ...

## 文档清单
| 文档 | 状态 | 评审重点 | 来源 |
| --- | --- | --- | --- |
| `pages/editor.md` | ready_for_review | 核心编辑闭环 | PRD 6.7 |

## 推进顺序
| 顺序 | 文档 | 分组 | 依赖 | 选择理由 |
| --- | --- | --- | --- | --- |
| 1 | `01-flow-contracts.md` | flow_gate | `00-control-sheet.md` | 先冻结核心流程、生命周期和路由归属 |
| 2 | `pages/editor.md` | core_flow_page | `01-flow-contracts.md` | 按核心用户旅程推进页面规格 |

## 当前评审对象
- 文档:
- 需要评审的问题:
  1. ...
- 自动通过条件:
- 需要确认的决策:

## 当前评审包
- 生成时已知问题:
- 独立评审阻塞问题:
- 可直接修正的问题:
- 暂不阻塞的建议:
- 合并后的用户确认问题:
  1. ...

## 最近独立评审
- 评审对象:
- Advisory conclusion:
- Blocking issues:
- Human confirmation needed:
- Non-blocking suggestions:
- Control sheet notes:

## 未决问题
| ID | 问题 | 负责人 | 阻塞项 |
| --- | --- | --- | --- |

## 上次评审后的决策
- ...
```

## 01-flow-contracts.md

```md
# Flow Contracts

## 流程: <name>

目标:

入口:

主路径:
1. ...

分支规则:
- ...

恢复规则:
- ...

出口:

涉及页面/对象:
- ...

验收标准:
- ...
```

## pages/<page>.md

```md
# <页面名称>

## 页面职责
用一段话说明该页面负责什么，以及明确不负责什么。

## 入口
- 来自 ...

## 出口
- 操作 -> 目标页面/结果

## 页面结构
描述主要区域与信息层级。必要时加入小型 ASCII 示意图。

## 页面状态
### default
- 触发条件:
- 展示内容:
- 主操作:
- 禁用操作:

### empty/loading/read_failed/submitting
- 触发条件:
- 展示内容:
- 恢复方式:

## 交互规则
- 用户操作 -> 系统响应

## 对象依赖
- `objects/<object>.md`: 使用时机与控制范围

## 文案与标签
- 主 CTA:
- 关键空态/错误文案:

## 验收标准
- ...

## 不做
- ...

## 来源追踪
- ...
```

## objects/<object>.md

```md
# <对象名称>

## 对象职责

## 使用位置
- 页面/流程:

## 打开/关闭规则
- 打开时机:
- 关闭时机:
- 保留上下文:

## 对象状态
### default/loading/failed/disabled/success
- 触发条件:
- UI 表现:
- 允许操作:
- 恢复方式:

## 交互规则
- 用户操作 -> 系统响应

## 验收标准
- ...

## 不做
- ...

## 来源追踪
- ...
```

## system/state-vocabulary.md

```md
# State Vocabulary

## 命名规则
- 页面状态 ID 使用 `<page>.<state>`。
- 对象状态 ID 使用 `<object>.<state>`。
- 生命周期阶段使用稳定的领域名称。

## 共享术语
| 术语 | 含义 | 作用范围 | 不用于 |
| --- | --- | --- | --- |
| loading | 正在读取数据 | page/object | 长时间生成任务 |
```

## system/scene-registry.md

```md
# Scene Registry

## Scene ID 规则
- 使用稳定 ID。
- 每个 scene 对应一个可评审的 prototype 状态。
- 不建模所有笛卡尔积组合。

## Scenes
| Scene | 目的 | Route | 页面/对象状态 | Fixture | 来源 |
| --- | --- | --- | --- | --- | --- |
```

## system/fixture-contracts.md

Create this only when prototype code is next and `scene-registry.md` field families are not concrete enough.

```md
# Fixture Contracts

## 文档职责
定义可直接驱动 prototype code 的 deterministic fixture。不得新增 scene、状态、route 或业务能力。

## Fixture 消费规则
- `route -> scene config -> fixture -> shell -> page body -> overlay -> object host`
- Fixture 只提供展示与 mock 写操作需要的数据，不表达新的产品状态。

## Shared Slices
| Slice | 必填字段 | 说明 |
| --- | --- | --- |
| `viewer` | ... | ... |

## Scene Fixtures
### `S01` / `<fixture_id>`
~~~json
{
  "viewer": {},
  "routeContext": {}
}
~~~

## Mock 写操作
| 操作 | 初始 scene | 变更 | 目标 scene / local state |
| --- | --- | --- | --- |

## 验收标准
- 每个实现期必做 scene 都有完整 fixture。
- 任一 fixture 字段都能追溯到 scene registry 的字段族或页面/对象规格。
```

## system/interaction-map.md

```md
# Interaction Map

## 文档职责
把可点击 prototype 中的用户动作映射到 route、scene、object state 或本地 mock mutation。

## Route / Scene Transitions
| 起点 | 用户动作 | 前置条件 | 结果 |
| --- | --- | --- | --- |

## Object Actions
| 宿主 | 对象 | 动作 | 结果 |
| --- | --- | --- | --- |

## Local Mock Mutations
| 操作 | 影响 slice | 变更规则 | 不得改变 |
| --- | --- | --- | --- |

## 验收标准
- 核心 CTA、菜单项、关闭、取消、提交、重试和失败恢复都有明确结果。
- 没有动作依赖未说明的全局隐式状态。
```

## system/mock-asset-plan.md

```md
# Mock Asset Plan

## 文档职责
定义高保真 prototype 所需的静态或生成式视觉资产，不定义真实生成服务。

## Canvas Assets
| Asset ID | 用途 | 尺寸/比例 | 出现场景 | 说明 |
| --- | --- | --- | --- | --- |

## Version Differences
| Version | 可见差异 | 结果卡摘要 | Mark/selection 支持 |
| --- | --- | --- | --- |

## Mark / Token Targets
| Token ID | Source version | 坐标 / bbox | 候选 | 默认标签 |
| --- | --- | --- | --- | --- |

## 验收标准
- 编辑器当前版本、历史版本、缩略图、结果卡、Mark、框选和 token 候选在视觉上可识别。
- 运行中、失败、导出、升级拦截不会替换当前稳定画布。
```

## system/component-specimens.md

```md
# Component Specimens

## 文档职责
定义跨页面重复组件的高保真 specimen、variant 和状态，不替代 page/object specs。

## Specimens
| Component | Variants / states | Used by | Tokens / notes |
| --- | --- | --- | --- |

## Required Examples
- Brief card: default / editing / uncertain / failed-adjacent
- Figure card: default / empty-list context / running indicator / menu-open
- Thread card: user / running / result / failure
- Form controls: default / disabled / loading / error

## 验收标准
- 不同实现者能按同一 specimen 复用视觉层级、密度、状态和文案位置。
- Specimen 不引入新产品能力。
```

## system/verification-matrix.md

```md
# Verification Matrix

## 文档职责
定义 prototype code 的 smoke、responsive screenshot、object open/close 和关键流程验收矩阵。

## Viewports
| Viewport | Size | 必查内容 |
| --- | --- | --- |
| desktop | 1440x900 | ... |
| notebook | 1280x800 | ... |
| mobile | 390x844 | ... |

## Scene Smoke Checks
| Scene | Route | 必须可见 | 必须禁用/隐藏 |
| --- | --- | --- | --- |

## Key Flow Checks
| Flow | Steps | Expected |
| --- | --- | --- |

## Object Checks
| Object | Open | Close | Submit / failure |
| --- | --- | --- | --- |

## 验收标准
- S01-S12 可独立打开。
- 关键 viewport 下无文本溢出、遮挡、主 CTA 丢失或画布不可读。
```

## decisions/decision-log.md

```md
# Decision Log

## D001: <决策>

状态: Accepted / Superseded / Open

背景:

决策:

被拒绝方案:
- ...

影响:

来源:
```

## handoff/<topic>.md

```md
# Implementation Handoff: <topic>

## 输入
- 规格:
- Prototype scenes:

## 必须与 Prototype 一致
- ...

## Prototype 近似项
- ...

## 工程说明
- ...

## 验收标准
- ...

## 未决问题
- ...
```
