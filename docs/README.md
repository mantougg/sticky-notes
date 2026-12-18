# 文档索引

本目录集中存放需要长期维护的项目文档。根目录的 `README.md` 是面向读者的项目简介，`AGENTS.md` 只保留 AI 代理的工作流程和指向这里的入口，`DESIGN.md` 是 UI 设计规范。

## 目录结构

```text
docs/
├── README.md                    # 文档地图、按任务查章节、维护规则
├── design/                      # 设计文档：产品做成什么样
│   └── sticky-notes-design-v0.1.0.md
└── development/                 # 开发文档：怎么开发、怎么验证
    └── coding-conventions.md    # 编码规范
```

| 位置 | 内容 | 何时更新 |
|---|---|---|
| [`../README.md`](../README.md) | 项目简介：是什么、计划特性、技术方案、路线图 | 项目状态或特性范围有变时 |
| [`../AGENTS.md`](../AGENTS.md) | AI 代理工作流程、当前阶段与文档入口 | 工作流程或阶段状态有变时 |
| [`design/`](design/sticky-notes-design-v0.1.0.md) | 总体设计文档：定位、功能范围、架构、数据、开发计划 | 设计决策有变时 |
| [`../DESIGN.md`](../DESIGN.md) | UI 设计规范：色彩、排版、几何、界面、交互、图标 | 界面或视觉规范有变时 |
| [`development/`](development/coding-conventions.md) | 编码规范与开发指南 | 约定有变、踩到新的坑时 |
| `../tasks/`（规划中） | 阶段状态、验证结果与未解决问题（设计文档 §5.1、§9） | 阶段开始、状态变化及验收后 |

## 按任务查章节

动手前先读完对应的章节。「设计文档」指 [`design/sticky-notes-design-v0.1.0.md`](design/sticky-notes-design-v0.1.0.md)。

| 要做的事 | 必读 |
|---|---|
| 写任何代码 | [`development/coding-conventions.md`](development/coding-conventions.md) |
| 初始化 workspace、选择或新增依赖 | 设计文档 §4、§5 |
| Markdown 解析、源映射、编辑命令 | 设计文档 §6（Winc 参考位置见 §6.1） |
| 编辑器的绘制、光标、键鼠与输入法 | 设计文档 §6；DESIGN.md §3、§6 |
| 窗口、置顶、托盘、快捷键、多窗口状态 | 设计文档 §3.4、§7 |
| 数据库、迁移、自动保存、配置 | 设计文档 §7.3、§8 |
| 任何界面、颜色、字体与排版 | DESIGN.md 全文 |
| 验收、测试、性能 | 设计文档 §9、§10 |
| 确认阶段状态、维护阶段记录 | 设计文档 §9；`../tasks/` 中已有的阶段记录（尚未创建时见根目录 README.md 和 AGENTS.md） |
| 纯文档检查与提交 | [`development/coding-conventions.md`](development/coding-conventions.md) §8；本页「维护规则」 |
| 引用第三方代码 | 设计文档 §11 |
| 查 CPUI 的用法 | 设计文档 §12 的官方文档与仓库链接 |

## 维护规则

- 设计内容只在 `design/` 和 `DESIGN.md` 里修改；其他文档用章节引用指向它们，不复制。
- 编码约定写进 `development/coding-conventions.md`，不写进 `AGENTS.md`。
- 阶段任务和验收标准以设计文档 §9 为准，实际进度以 `tasks/` 的阶段记录为准；没有记录时不得据任务表推断已完成。尚未开始任何阶段时，由根目录 `README.md` 和 `AGENTS.md` 说明当前状态。
- 阶段状态变化时，同步更新阶段记录及根目录 `README.md`、`AGENTS.md` 的当前阶段和下一步；记录要求见设计文档 §9。当前尚未创建 `tasks/`，待阶段开始时按需建立，不提前创建全部阶段文件。
- 新增文档时，同步更新上面的目录结构和「按任务查章节」。
- 设计文档用版本号命名（如 `-v0.1.0.md`），修订时更新文档头部的修订号和日期。
- 文档使用简体中文。
