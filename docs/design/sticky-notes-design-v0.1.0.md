# CPUI Markdown 桌面便笺设计方案

- 版本：v0.1.0
- 文档修订：R3（明确依赖锁定时机、阶段记录与检查范围）
- 日期：2026-12-18
- 项目名称（暂定）：Sticky Notes
- 技术路线：Rust + CPUI + 原生 Markdown 编辑器
- 目标平台：Windows 优先，兼顾 Ubuntu/Linux
- 文档状态：初版设计，供本地开发及技术验证

## 1. 项目定位

开发一个轻量、可长期驻留桌面的 Markdown 便笺工具。用户可以通过托盘或快捷键创建多张便笺，独立拖动、缩放、置顶并直接编辑 Markdown 内容。将原生 Markdown 编辑能力封装为独立组件，便于未来在其他 Rust 桌面应用中复用。

产品重点是“随手记录、随时查看、即刻修改”，不是完整文档编辑器或知识库。

### 1.1 核心设计原则

1. 纯 Rust 原生 UI，不依赖 WebView、浏览器运行时或 JavaScript。
2. 低资源占用：空闲时不主动重绘，多窗口共享应用状态、字体及渲染资源。
3. Markdown 原文是唯一持久化的正文数据；渲染结果、光标映射和布局是派生数据。
4. 便笺与窗口一一对应，窗口是单应用进程中的独立原生窗口。
5. 先验证 CPUI 和 Winc 实时编辑技术路线，再扩展业务功能；不直接改造整个 Winc。
6. 本地优先、离线运行；默认不加载远程图片或其他外部资源。

## 2. 功能范围

| 功能 | v0.1.0 必须实现 | 后续扩展 |
|---|---|---|
| 便笺 CRUD | 新建、编辑、关闭、重新打开、删除/回收 | 归档、分类、标签、批量管理 |
| 多窗口 | 多张便笺同时显示、各自拖动缩放、独立状态 | 多显示器快捷布局、窗口吸附 |
| 置顶 | 普通/全局置顶切换、恢复上次状态 | 桌面层固定、穿透、透明度 |
| Markdown | 实时编辑、源码模式、预览模式、常用语法 | 表格编辑、图片、数学公式、Mermaid |
| 编辑交互 | 中文输入、选择、复制粘贴、撤销重做、任务项切换 | Slash 菜单、拖拽块、复杂格式工具栏 |
| 字体与排版 | 界面、正文、代码字体分别设置；字号、字重、行高、字体回退；全局默认及单张便笺覆盖 | 本地字体文件导入、更多排版选项 |
| 本地存储 | 自动保存、启动恢复、异常退出后恢复最近已保存内容 | 手动备份、数据导入导出、同步 |
| 系统集成 | 托盘、全局新建快捷键、单实例、显示管理页 | 开机自启、快捷键自定义、多平台优化 |
| 便笺管理 | 列表、搜索、打开/隐藏、颜色、删除恢复 | 全文索引、历史版本 |

以下不属于首版目标：云同步、账号系统、AI 聊天、协同编辑、完整 Winc 功能、富媒体附件、嵌入 Windows Explorer 桌面层。

## 3. UI 与交互设计

### 3.1 便笺窗口

建议默认尺寸 320×380 逻辑像素，最小尺寸 220×180；均为设计默认值，可按实际体验调整。采用无系统标题栏窗口，留出独立拖动区域和可缩放边界。

```text
┌─────────────────────────────────────┐
│ 拖动区域           ＋  置顶  ⋯  ×   │
├─────────────────────────────────────┤
│ 今日待办                            │
│                                     │
│ ☑ 梳理 Skill 清单                    │
│ ☐ 整理 ACP 接入方案                   │
│ ☐ 准备 IDE 培训                       │
│                                     │
│ 技术备忘                            │
│ Rust + CPUI                        │
│                                     │
├─────────────────────────────────────┤
│                    已保存 · Markdown│
└─────────────────────────────────────┘
```

- 标题栏从左至右：拖动区域、新建、置顶切换、更多菜单、关闭。拖动不应抢占正文选区操作。
- 窗口背景可选淡黄、浅蓝、浅绿、浅粉、浅灰；支持深色方案。正文需保证对比度与可读性。
- 工具栏保持克制，编辑命令放在右键菜单或更多菜单中；保存失败时显示明确状态及重试入口。
- 关闭窗口仅隐藏/关闭该便笺的显示，不删除正文；从管理窗口或托盘重新打开。
- 用户通过明确的删除操作将便笺移入回收站；永久删除需要确认。
- 默认使用实时编辑模式，支持滚动、文字选择、字体与排版设置；标题从正文首行派生（不重复存储独立标题）。

### 3.2 管理窗口

统一展示所有未删除便笺和回收站，支持搜索、按更新时间排序、修改颜色、打开/隐藏单张便笺以及全部显示/隐藏。点击列表项打开或聚焦已有窗口，避免同一便笺的重复窗口。

默认启动时恢复上次可见便笺；没有便笺时打开管理窗口。关闭管理窗口后若托盘可用，应用仍运行。若托盘不可用，保留可访问的管理窗口，避免后台无法找回。

### 3.3 Markdown 模式

| 模式 | 行为 |
|---|---|
| Live（默认） | 格式化内容直接可编辑，光标接触 Markdown 元素时露出必要语法标记 |
| Source | 普通多行源码编辑，显示完整原文 |
| Preview | 只读格式化显示，可选择复制；任务项是否可交互由模式权限明确控制 |

模式切换必须共用同一个 Document，不进行 HTML 转 Markdown 往返转换，不因切换改变正文；尽可能保留光标、选区和滚动位置。

### 3.4 置顶语义与平台差异

- 普通模式：可被其他窗口覆盖。
- 全局置顶模式：位于普通窗口之上；使用 CPUI 的窗口置顶接口动态切换。
- “钉在桌面层”是不同功能（位于壁纸上方、普通应用下方且与桌面交互相关），首版不实现。
- Windows 重点验证无边框窗口、拖动/缩放、任务栏表现、DPI、多显示器与系统休眠恢复。
- X11 与 Wayland 分开验收。CPUI 文档明确指出 Wayland 不支持通用置顶接口；Linux Wayland 下允许降级为普通窗口，并提示用户，不虚报置顶成功。

### 3.5 字体与排版设置

在管理窗口提供「设置 → 外观与字体」页面，在单张便笺的更多菜单提供「字体与排版」入口。全局设置影响所有继承默认值的便笺，单张便笺的设置仅影响自身。支持恢复默认值或恢复继承。

| 配置项 | 默认值/建议 |
|---|---|
| 界面字体 / 字号 | 跟随系统，13 逻辑 px |
| Markdown 正文字体 | 跟随系统，可选择 Maple Mono NF CN、微软雅黑等已安装字体 |
| 正文字号 / 字重 | 15 逻辑 px / 400，允许设置 12–28 px 及常规字重 |
| 代码字体 / 字号 | 系统等宽字体（可选 Maple Mono NF CN），14 逻辑 px |
| 行高 | 1.5 倍，可调整 1.0–2.2 倍，由实际字体度量约束最小行高 |
| 字体回退 | 按优先级指定中文、英文及 Emoji 候选字体，最终回退至系统 |
| CJK 字形 | 简体中文 zh-CN（可跟随系统或切换） |

提供已安装字体的选择列表、搜索、即时预览样例及保存/恢复默认设置；字体枚举能力和运行时注册需在 T01 验证。无法枚举时允许输入字体名称，并提示找不到的字体自动回退。对于无法热切换的字体注册，提示重新打开窗口或重启应用后生效，不能误报实时应用成功。正文、代码、源码模式使用统一的字体配置来源；标题字号与正文成比例，粗体与斜体保留 Markdown 的语义样式。

本地 TTF/OTF 字体文件导入列为后续增强，不把字体随应用内置作为首版强制要求。若分发字体，须核实其授权。

## 4. 技术选型

| 层次 | 技术或依赖 | 说明 |
|---|---|---|
| 应用语言 | Rust 2024 edition | CPUI 0.4 要求 Rust 1.89+；实际 MSRV 在锁定依赖后确认 |
| 原生 GUI | cpui 0.4.x | 多窗口、布局、控件、窗口操作 |
| 绘制 | CPUI Painter / Canvas，自定义 Widget | 先验证公开绘制接口；必要时使用 cpui-render |
| 底层渲染 | cpui-render 0.4.x（按需） | 复用 Winc 排版能力时重点验证版本及绘制桥接 |
| 字体 | CPUI FontSet / FontStack / FontSpec / FontKind | 系统字体及候选栈，注册后用于 Widget 和自定义 Canvas；动态注册与枚举另行验证 |
| Markdown | pulldown-cmark 0.13.x | CommonMark / GFM 解析、源偏移 |
| 文本模型 | String 或 Ropey 1.x | 短便笺先采用简单模型；复杂编辑按需使用 Rope |
| Unicode | unicode-segmentation | 组合字符、emoji、光标边界 |
| 系统集成 | cpui-desktop（版本验证后锁定） | 优先复用 CPUI 托盘、全局快捷键和单实例能力 |
| 数据库 | rusqlite（bundled 可选） | SQLite 本地持久化 |
| 配置 | serde、directories、uuid | 序列化、应用数据位置、稳定标识 |
| 日志 | tracing / tracing-subscriber | 不默认记录便笺内容 |
| Windows 扩展 | windows / windows-sys（按需） | 仅在 CPUI 未覆盖必要平台接口时引入 |

不默认引入 winit 事件循环、GPU 框架、Tokio 或其他完整 UI 框架。CPUI 是唯一应用 UI 宿主，避免重复管理事件循环。如果必须扩展 CPUI，应优先使用其公开接口或维护一个小型适配层。

版本策略：T00 选择可编译运行基础窗口的初始依赖版本并提交 Cargo.lock，保证后续验证可复现；T01 技术验证后，按结果调整并确认兼容的 CPUI 及其子 crate 版本，同步更新 Cargo.lock。Winc 参考代码固定 commit，而不长期跟随 dev 分支。建议初始参考 commit：d779128b9d745aabc2c32b44199c4da6ad7d21d8（前期读取到的 Winc dev 树）。

## 5. 总体架构

```mermaid
flowchart TD
    T[系统托盘 / 全局快捷键] --> A[Notes App]
    M[管理窗口] --> A
    N[多个独立便笺窗口] --> A
    A --> W[CPUI Window Manager]
    A --> E[Markdown Editor Widget]
    A --> C[Notes Core]
    E --> MD[Markdown Core]
    E --> R[CPUI 渲染与输入适配]
    C --> S[Notes Storage]
    S --> DB[(SQLite)]
```

### 5.1 Workspace 目录

```text
sticky-notes/
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── README.md
├── DESIGN.md
├── AGENTS.md
├── crates/
│   ├── markdown-core/       # 原文模型、解析、编辑操作、映射
│   ├── markdown-editor/     # CPUI Widget、布局、绘制、光标及输入
│   ├── notes-core/          # 便笺领域模型、业务命令
│   ├── notes-storage/       # SQLite、迁移、读写和恢复
│   └── notes-app/           # 窗口、主题、字体管理、管理页、托盘、入口
├── assets/
└── tasks/                   # 分阶段开发任务和验收记录
```

依赖方向：

- markdown-core 不依赖 CPUI、数据库或便笺业务。
- markdown-editor 仅依赖 markdown-core 与 CPUI 相关接口。
- notes-storage 实现 notes-core 定义的持久化契约。
- notes-app 组合各模块，并负责窗口状态与 UI 线程协调。
- 起步阶段允许同一 crate 内使用模块验证，稳定后再提取独立 crate，避免为拆分而拆分。

## 6. Markdown 编辑器设计（核心）

### 6.1 Winc 参考实现

Winc 是技术参考而非应用基座。前期已检查其仓库：使用 cpui-render 与 winit 自建应用窗口及编辑系统，而非直接使用 CPUI 上层 Widget；不能把其 Markdown 预览代码视作可直接导入的 CPUI 组件。

| 参考位置（仓库相对路径） | 用途 |
|---|---|
| crates/winc-preview/src/markdown.rs | 解析块、行内元素及源位置 |
| crates/winc-preview/src/markdown/reveal.rs | 按光标显示相关 Markdown 标记 |
| crates/winc-preview/src/markdown/incremental.rs | 局部解析及全文回退条件 |
| crates/winc-typeset/src/lib.rs | 排版上下文、LaidBlock 和 Item、文字布局 |
| crates/winc-app/src/app/preview/markdown/live.rs | 实时编辑事件、回车退格、列表操作 |
| crates/winc-app/src/app/preview/markdown/live_caret.rs | 源位置和显示位置换算、光标移动 |
| crates/winc-app/src/view/preview/markdown.rs | 分块排版与绘制缓存 |
| crates/winc-core/ | 文本编辑、选区、历史记录 |

提取应从与应用无关的解析、映射和编辑规则开始，随后适配排版；最后处理键盘、鼠标与 IME。Winc 的 live.rs/live_caret.rs 是 App 内部实现，依赖活动文档、选择状态、布局及事件系统，不建议整文件直接搬运。

### 6.2 编辑与渲染链路

```mermaid
flowchart LR
    I[键鼠 / IME 输入] --> C[编辑命令]
    C --> D[Markdown Document]
    D --> P[解析与 SourceMap]
    P --> L[布局与光标映射]
    L --> R[原生绘制]
    R --> H[命中测试]
    H --> C
    D --> S[版本快照 / 自动保存]
```

Document 保存原始 UTF-8 Markdown、版本号、选区和撤销/重做历史；渲染中的文字片段需要记录对应原文范围。点击、拖选、键盘移动及命令操作均以文档位置为基准。

建议内部统一使用字节偏移表示原文范围，进入 Rope 操作前显式转换成字符偏移，光标移动使用 Unicode 字素边界。不得将字节、Unicode 标量数量、字素簇数量及屏幕坐标混用。

- Parser：使用 pulldown-cmark 的 offset iterator 构造块与行内元素及源映射。
- Reveal：只展开光标接触的 Markdown 标记，不整体替换为源码；输入法预编辑在布局层叠加，提交时才修改文档。
- Layout：按显示宽度生成文字片段、行、块、复选框及可点击区域；鼠标命中必须能够找到对应文档位置。
- Render：优先 CPUI 原生绘制；选中背景、光标、滚动裁剪、字体 fallback 与布局统一。
- Commands：InsertText、Delete、ReplaceRange、Enter、ToggleTask、Undo、Redo、MoveCaret 等。
- SourceMap：显式处理隐藏语法、转义、渲染生成字符、链接文本与软换行；对无唯一对应的显示位置定义稳定吸附规则。
- IME：接收合成、提交、取消事件，支持候选框跟随光标；不把中间组字反复写入正文或撤销历史。

### 6.3 首版语法范围

| 语法 | 编辑行为 |
|---|---|
| 普通段落、空行 | 编辑、换行、选区、自动换行 |
| # 标题 | 层级字号，必要时显示标记 |
| 粗体、斜体、删除线、行内代码 | 格式化显示，光标进入时可编辑标记 |
| 有序/无序列表 | 回车续项、空项回车退出列表、基本缩进 |
| GFM 任务列表 | 点击复选框精确修改原文的任务标记，可撤销 |
| 引用、分隔线 | 原生绘制并保持对应源位置 |
| 围栏代码块 | 等宽字体和原样编辑，语法高亮后续扩展 |
| 链接 | 显示文字，显式打开；默认仅允许安全的 http/https 链接 |

未完整支持的语法可以回退到原文显示，保存时不得丢失或强制改写。首版暂不做表格所见即所得编辑、HTML 渲染、图片、公式和 Mermaid。

### 6.4 对外接口目标（伪代码）

以下为自定义组件的接口设计，并非 CPUI 当前公开 API，具体事件和生命周期须经 T01 验证后确定。

```rust
struct MarkdownDocument {
    source: String,
    revision: u64,
    // history, selection ...
}

enum EditorMode { Live, Source, Preview }

struct EditorOptions {
    mode: EditorMode,
    typography: ResolvedTypography, // 已解析的正文、代码字体及排版参数
    read_only: bool,
}

enum EditorEvent {
    Changed { revision: u64 },
    LinkActivated { url: String },
}

// 应用持有 Document 与每个编辑器实例的交互状态；
// Widget 渲染和事件处理不能创建第二份可独立编辑的正文。
```

### 6.5 性能策略

首版短文档优先全文解析，保证正确性；实际性能不达标时再增加增量解析，不提前引入大型编辑器的全部复杂性。缓存键包含 Document revision、可用宽度、字体栈标识、字号、字重、行高、CJK 字形、主题、DPI 等布局依赖；光标与选区变化只更新受影响的状态。增量解析遇跨块影响（围栏、链接定义、跨块列表等）必须全文回退。

不得每帧读取数据库、重新解析未修改文档或持续轮询。窗口隐藏后停止无必要的布局和绘制，保存操作独立于窗口可见性。

### 6.6 字体管理与渲染适配

CPUI 文档提供 FontSet、FontSpec、FontStack、FontKind 以及 Options::fonts()；Widget 可通过 .font(kind)、.text_size()、.font_weight()、.line_height() 设置样式，自定义 Canvas 可通过 Font 组合字体类型、字号和样式并测量、绘制文字。

- 在 notes-app 中集中管理全局字体配置和便笺覆盖值，由 FontManager 解析为编辑器的 ResolvedTypography；Markdown Core 不依赖字体系统。
- 初始化时注册已知字体栈，记录字体配置与 FontKind 的映射。正文、代码、UI 使用独立字体角色；FontKind 是运行时标识，不持久化，以字体名称和回退顺序保存配置。
- 布局测量、文本绘制、光标和命中测试必须使用同一套字体及字形塑造结果，避免更换字体后鼠标点击位置与显示文字偏离。
- 修改字体、字号、字重、行高或 DPI 时失效相关布局缓存，重新计算行高、折行、光标坐标及滚动范围；保留原文选区、光标位置与滚动锚点，不新增文档编辑历史。
- 多窗口共享字体资源和字形缓存，每张便笺独立维护布局缓存和排版覆盖值。字体更新需通知所有继承全局设置的窗口。
- FontSet 注册、自定义 Widget 的测量/绘制桥接、运行时字体切换及系统字体枚举均需通过 T01 验证。若只能启动时注册字体，允许保存后重启；不引入另一套字体渲染引擎作为默认方案。

## 7. 多窗口与领域模型

### 7.1 状态数据

```rust
struct Note {
    id: uuid::Uuid,
    markdown: String,
    color: NoteColor,
    created_at_ms: i64,
    updated_at_ms: i64,
    revision: u64,
    deleted_at_ms: Option<i64>,
}
struct NoteWindowState {
    note_id: uuid::Uuid,
    bounds: Option<WindowBounds>,
    monitor_hint: Option<String>,
    pinned: bool,
    visible: bool,
    mode: EditorMode,
    typography_override: TypographyOverride,
}
struct WindowBounds {
    x: f64,
    y: f64,
    width: f64,
    height: f64,
}
```

应用维护 NoteId 到窗口标识的映射，以及便笺 Document 的内存状态。一张便笺最多存在一个实体窗口；重复打开只聚焦已有窗口。不同窗口不得共享光标、滚动、IME 预编辑状态。

窗口坐标以统一逻辑像素保存，平台适配时转换；启动恢复需检查显示器拓扑和 DPI，窗口落到屏幕外时将其移回可见工作区。Wayland 不能保证全局位置恢复时仅恢复可支持的尺寸与状态。

### 7.2 生命周期

1. 应用启动：初始化日志、数据库迁移、加载便笺元数据、注册单实例和托盘，恢复可见窗口。
2. 新建便笺：分配 ID 并持久化初始记录，创建对应窗口；创建失败可从管理页重试。
3. 编辑：更新文档与 revision，更新保存状态并启动防抖。
4. 置顶：修改平台窗口状态；成功后更新持久化状态。
5. 关闭窗口：提交编辑快照保存，记录不可见状态，释放该窗口布局资源；不删除便笺。
6. 删除：软删除并关闭窗口；恢复时可重新打开。
7. 退出：停止接受新操作，提交最新正文和窗口状态并等待数据库写入完成；失败时允许重试或由用户确认退出。

全局快捷键建议默认 Ctrl+Alt+N（Windows/Linux 可配置；注册失败时保留托盘入口）。示例快捷键不是 CPUI 已验证的具体 API。

### 7.3 字体与排版模型（设计伪代码）

```rust
struct FontStackConfig {
    family: String,         // "system" 表示跟随系统
    fallback: Vec<String>,  // 顺序尝试，缺失时系统回退
}

struct TypographyConfig {
    body_font: FontStackConfig,
    body_size: f32,
    body_weight: u16,
    code_font: FontStackConfig,
    code_size: f32,
    line_height: f32,
    cjk_language: Option<String>,
}

struct TypographyOverride {
    body_font: Option<FontStackConfig>,
    body_size: Option<f32>,
    body_weight: Option<u16>,
    code_font: Option<FontStackConfig>,
    code_size: Option<f32>,
    line_height: Option<f32>,
    cjk_language: Option<String>,
}
```

全局默认配置存于 settings；单张便笺使用可选覆盖字段，None 表示继承全局值。界面字体及字号全局统一，不作为便笺覆盖项。配置变化独立于 Markdown 文档 revision，避免修改外观被错误记录为正文编辑。

## 8. 数据持久化

### 8.1 SQLite 结构

```sql
CREATE TABLE notes (
    id TEXT PRIMARY KEY,
    markdown TEXT NOT NULL DEFAULT '',
    color TEXT NOT NULL DEFAULT 'yellow',
    created_at_ms INTEGER NOT NULL,
    updated_at_ms INTEGER NOT NULL,
    revision INTEGER NOT NULL DEFAULT 0,
    deleted_at_ms INTEGER
);

CREATE TABLE note_windows (
    note_id TEXT PRIMARY KEY REFERENCES notes(id) ON DELETE CASCADE,
    x REAL, y REAL, width REAL, height REAL,
    monitor_hint TEXT,
    pinned INTEGER NOT NULL DEFAULT 0,
    visible INTEGER NOT NULL DEFAULT 1,
    mode TEXT NOT NULL DEFAULT 'live',
    typography_override TEXT NOT NULL DEFAULT '{}' -- JSON，仅保存显式覆盖值
);

CREATE TABLE settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL
);
```

- 使用迁移机制维护 schema 版本（PRAGMA user_version 或迁移表）；启动先迁移，再打开窗口。
- SQLite 单写者，开启 foreign_keys，设置 busy_timeout；WAL 模式和同步策略经测试后选择。
- 内容、颜色、窗口状态等按需更新，不为每次键入写整张便笺。搜索首版可在内存或以参数化 SQL 实现，FTS5 后续按需加入。
- 数据目录由系统应用数据路径解析，不依赖当前工作目录；提供“打开数据目录”入口。
- 备份采用 SQLite Backup API 或一致性快照，不直接复制正在写入的数据库主文件。

### 8.2 字体配置持久化

settings 中使用 typography 键保存全局配置 JSON；note_windows.typography_override 保存对应便笺的覆盖 JSON。旧版本若已经使用 font_size 列，迁移时将用户明确设置的字号转换至覆盖值；未单独设置的便笺保持继承，不强制固定字号。损坏或缺失的字段按默认值恢复，未知字体自动回退。

全局配置示例（应用自定义格式，并非 CPUI 自带配置）：

```json
{
  "ui_font_family": "system",
  "ui_font_size": 13,
  "body_font": {
    "family": "Maple Mono NF CN",
    "fallback": ["Microsoft YaHei UI", "Noto Sans CJK SC"]
  },
  "body_size": 15,
  "body_weight": 400,
  "code_font": {
    "family": "Maple Mono NF CN",
    "fallback": ["Consolas", "monospace"]
  },
  "code_size": 14,
  "line_height": 1.5,
  "cjk_language": "zh-CN"
}
```

配置仅为示例；默认仍跟随系统字体，不能假设用户已安装 Maple Mono NF CN。

### 8.3 自动保存

建议输入后 300–500ms 防抖，持续输入时设置最长约 2s 的提交间隔。这是目标参数，需实际测量。

每次保存任务携带 NoteId、revision 和完整正文快照。后台单写者合并待保存任务，同一便笺以最新 revision 为准，并拒绝旧版本覆盖新版本。界面只有在最新 revision 收到成功回执时显示“已保存”。

数据库异常不得清空便笺或静默关闭。保留未保存内存内容、显示错误并提供重试及复制原文的入口。正常关闭/退出应等待刷新完成；进程被强制终止时仅保证最近已提交的数据，并非零数据丢失。

## 9. 开发计划与验收

按以下顺序开发，每个实现阶段通过测试和验收后独立提交 Git commit；纯文档维护可按编码规范 §8 独立检查并提交。先解决技术不确定性，再增加功能。

本节任务表定义计划与验收标准，不代表完成状态。阶段开始时按需建立 `tasks/T0x.md`，至少记录阶段状态（进行中、受阻、已完成）、验证结果（检查命令或操作、结果、未验证项）及未解决问题；受阻时说明原因，验收后更新结论。实际进度以这些记录为准，状态变化时同步更新 `AGENTS.md` 和 `README.md` 的当前阶段与下一步。尚未开始的阶段无须提前创建记录；在没有阶段记录时，以两个入口文件明确记载的项目状态为起点，不推断任务已完成。

| 任务 | 内容 | 完成标准 |
|---|---|---|
| T00 项目初始化 | Cargo Workspace、初始 Cargo.lock、README、AGENTS、测试命令 | Windows 上编译、运行基础 CPUI 窗口 |
| T01 技术验证 | 自定义绘制、文本布局、Raw 输入、IME、命中测试、双窗口、置顶、托盘、字体栈与热切换、依赖兼容性 | 两张可编辑窗口；中文输入、选区及字体回退可靠；验证字体枚举/注册、Winc 排版桥接，确认兼容依赖版本并记录限制 |
| T02 Markdown Core | 原文模型、解析、源映射、编辑命令、撤销重做 | CommonMark/GFM 测试、UTF-8 边界、源文档保真 |
| T03 Markdown Widget | Source/Preview，再实现 Live、标记显隐、光标、滚动、任务项 | 不破坏原文；中文/emoji 录入与编辑；点击任务项可撤销 |
| T04 便笺与窗口管理 | CRUD、无边框窗口、颜色、置顶、独立状态、单便笺字体覆盖 | 创建 10 张便笺、无重复窗口、正常关闭不删除；各窗口排版独立 |
| T05 本地存储 | DB 迁移、自动保存、启动恢复、软删除 | 重启恢复、过期 revision 防覆盖、保存错误可见 |
| T06 管理与系统集成 | 便笺列表、搜索、回收站、托盘、全局快捷键、单实例、全局字体设置 | 关闭管理页后可恢复；快捷键冲突可降级；字体配置可保存、预览和恢复默认 |
| T07 体验与性能 | DPI、多显示器、长文本、跨平台验证、release 构建 | 测量结果、已知问题、安装包或便携运行包 |

T01 是技术决策门：若 CPUI 公开 Widget 无法可靠接收 IME 或精确复用 Winc 排版输出，先实现可工作的 Source + Preview 并验证可维护的自定义组件桥接；必要时提出最小 CPUI 扩展方案。不要静默改用 WebView 或引入第二个事件循环，也不要把演示画布误认为完整实时编辑器。

## 10. 测试与性能验收

### 10.1 功能测试清单

- Markdown 源码往返：未编辑内容不发生改变；源码/预览/实时模式切换不改变内容。
- 多字节字符：中文输入法合成、emoji、组合音标、退格/删除、选区、剪贴板、撤销/重做。
- 隐藏标记：光标进出粗体、链接、标题、空列表项，移动和点击位置正确，无明显跳动。
- 字体与排版：分别设置界面、正文、代码字体，验证 Maple Mono NF CN、中英混排、Emoji、缺失字体回退、行高和字重；更换字体后点击/选区/光标与文字一致。全局默认仅影响继承者，单便笺覆盖及重启恢复正确。
- 多窗口：每张便笺的光标、选区和滚动独立；新增、关闭、隐藏、重复打开正确。
- 系统环境：Windows DPI 100%/150%/200%、副屏拔除、任务栏、托盘退出、快捷键冲突。
- 数据可靠性：快速多次输入、关闭时保存、数据库被占用、写入失败、强制结束进程后恢复已提交快照。
- Linux：分别测试 X11 和 Wayland；记录窗口置顶、定位、托盘及 IME 的平台缺失或降级，不阻断 Windows 首版。

### 10.2 性能目标（待实测）

在同一台 Windows 机器、release 构建、相同字体/DPI 下测试；记录机器配置、版本、窗口数量与数据量。以下不是 Winc/CPUI 官方性能承诺。

| 指标 | 初始目标或测试方法 |
|---|---|
| 冷启动 | 从启动到第一张便笺可输入，目标 500ms 内 |
| 空闲 CPU | 1、5、10 窗口，每组静置 60 秒；目标总进程平均不超过 1%（按全机归一） |
| 空闲内存 | 记录 1、5、10 窗口 working set 与 private bytes，关注增量而非套用官方单窗口数据 |
| 编辑延迟 | 1KB/10KB/100KB 中文混合 Markdown，记录输入至呈现 P50/P95，常规便笺 P95 目标 50ms 内 |
| 多窗口资源 | 关闭/隐藏后测量内存及 CPU 回落，不出现持续增长 |
| 保存 | 正常退出后重新启动核对所有便笺；强杀仅核对已确认保存版本 |

代码、依赖或构建配置变更在 Cargo workspace 建立后执行完整开发自检：cargo fmt --all -- --check、cargo clippy --workspace --all-targets -- -D warnings、cargo test --workspace、cargo build --release --locked。纯文档变更只检查本地链接、章节引用和相关文档的一致性，无须运行 Cargo 自检；workspace 尚未建立时，Cargo 自检记为「不适用」。平台特定 UI 行为需要人工运行验证，不仅依赖单元测试。

## 11. 许可证与代码复用边界

CPUI 当前使用 Apache-2.0；Winc 当前仓库为 GPL-3.0-or-later。Winc README 表示 0.2.0 以前版本使用 Apache-2.0，但尚未核实早期版本是否具备所需 Markdown 编辑功能。

首版开始前明确项目授权策略：

- 个人试验或 GPL 兼容发布：可在遵守许可证的前提下提取 Winc 源代码；保留来源、版权、修改记录和分发所需的许可证/对应源码。
- 希望将 Markdown Editor 作为 Apache-2.0/MIT 独立组件或未来并入闭源产品：不要直接复制当前 Winc GPL 实现。应独立设计实现、使用许可兼容的依赖，或获得明确的额外授权；早期版本需核实具体 tag、文件及许可证。
- 无论哪种路线，不复刻整个 Winc 的界面、图标或品牌；为便笺设计独立界面。
- 独立 crate 划分本身不会消除 GPL 组合分发义务。正式分发前核对完整依赖及授权。

建议默认先使用 Apache-2.0 的 CPUI 建立新项目，参照 Winc 公开技术架构和思路进行验证；是否直接复用 GPL 源码由项目所有者决定，不预先承诺最终发布许可证。

## 12. 参考资料

- CPUI：https://github.com/DEEIX-AI/cpui
- CPUI 入门与窗口接口：https://cpui.io/guides/guide/
- CPUI 自定义组件：https://cpui.io/guides/widgets/
- CPUI 设计：https://cpui.io/guides/design/
- CPUI 字体及主题配置：https://cpui.io/guides/theming/#61-weights-languages-and-fonts-for-other-kinds-of-text
- Winc：https://github.com/DEEIX-AI/Winc
- Winc Workspace：https://github.com/DEEIX-AI/Winc/blob/dev/Cargo.toml
- Winc Markdown 解析：https://github.com/DEEIX-AI/Winc/tree/dev/crates/winc-preview/src/markdown
- Winc 排版：https://github.com/DEEIX-AI/Winc/tree/dev/crates/winc-typeset
- Winc 实时编辑：https://github.com/DEEIX-AI/Winc/blob/dev/crates/winc-app/src/app/preview/markdown/live.rs
- Winc 光标映射：https://github.com/DEEIX-AI/Winc/blob/dev/crates/winc-app/src/app/preview/markdown/live_caret.rs
- Winc 许可证：https://github.com/DEEIX-AI/Winc/blob/dev/LICENSE

> 本设计基于已经查看的项目文档与源码结构，尚未进行本地编译、组件移植或资源实测。组件 API、依赖版本兼容性、置顶和中文输入法以 T01 验证为准；后续以实际测试修订本设计。
