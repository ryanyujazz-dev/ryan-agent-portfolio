# AGENTS.md

## 项目目标

这是 Ryan 的 AI 产品经理作品集原型。核心目标是用极简、克制、具有编辑感的网页，展示 Agent 产品化、企业级可信 AI、生成式工作流以及产品评测能力。

当前交付为静态作品集原型：

- 项目文件夹：`ryan-agent-portfolio/`
- 主文件：`ryan-agent-portfolio/ryan-agent-portfolio.html`
- 视频资源：`ryan-agent-portfolio/assets/videos/`
- 技术形式：原生 HTML、CSS、JavaScript
- 外部依赖：Mermaid 11 ESM CDN，仅用于项目逻辑链路图
- 不使用构建工具、前端框架或后端服务

除非用户明确要求，不要把项目迁移为 React、Vue、Next.js 或引入构建流程。

## 信息架构

页面通过 URL hash 路由：

| 路由 | 页面 | 说明 |
| --- | --- | --- |
| `#home` | 首页 | 仅展示头像与“作品 / 方法 / 关于”三个竖向入口 |
| `#work` | 作品页 | 3B 编辑式双栏布局与四个项目入口 |
| `#method` | 方法页 | Ryan 的 AI 产品方法框架与工作原则 |
| `#about` | 关于页 | 简历式个人信息、项目经历与能力矩阵 |
| `#project/norm-agent` | 建筑规范 Agent | 项目详情 |
| `#project/gen-studio` | 建筑生图工作台 | 项目详情 |
| `#project/code-agent` | DeepSeek Code Agent | 项目详情 |
| `#project/jammate` | Jammate 音乐 Agent | 在主文件内直接承载 Jammate 完整案例 |

`showHome()`、`showSection()`、`showProject()`、`showCustomCase()` 和 `route()` 负责页面切换。新增路由时必须继续使用现有 hash 路由方式，并保证浏览器前进、后退可用。

## 必须保留的设计规则

1. 视觉语言保持极简、冷静、专业，参考 Cursor 官网的留白、排版密度与产品演示窗口，但不要直接复制品牌元素。
2. 禁止使用大面积黑色背景。
3. 页面底色使用偏冷的灰蓝色，不要改成暖灰、米色或奶油色。
4. 主题色为蓝色：
   - 主蓝：`#4f7cff`
   - 项目悬浮蓝：`#3f6fca`
   - 深蓝：`#315fb8`
5. 作品页四个项目的悬浮背景必须统一为建筑规范 Agent 当前的 `#3f6fca`。
6. 作品集主 shell 复用同一套字体、边框、圆角、颜色变量与动效曲线；Jammate 作为用户指定的完整案例在主文件内保留其原页面内容与样式。
7. 标题栏左侧只显示文字 `Ryan | AI Product Portfolio`，其左边不放图标。
8. 标题栏右上角不放“观看演示”按钮。项目页只保留“返回作品”入口。
9. 动效应克制，以颜色、位移、轻微旋转和淡入为主；必须兼容 `prefers-reduced-motion`。
10. 移动端应保持可读、可点击，不能依赖桌面悬浮才能访问内容。

## 首页规则

- 首页不是作品列表。
- 首页主体只能包含头像和位于头像右侧的三个竖向按钮：作品、方法、关于。
- 桌面端使用左右布局；移动端可以改为上下布局。
- 当前头像是字母 `R` 的圆形占位。用户提供真实头像后，应替换占位内容，同时保留圆形裁切、尺寸与响应式行为。
- 三个入口的悬浮蓝与作品卡片悬浮蓝保持一致。

## 作品页规则

- 当前 `#work` 页面来自最初的 3B 方向，是正式作品页，不要再当作首页。
- 保留左侧大标题与右侧纵向项目卡片的结构。
- 四个项目都应能进入各自的详情页。
- 项目名称、类型和说明可以随着真实材料更新，但不要编造业务结果或增长数据。

## 项目详情规则

通用模板项目详情页应以产品经理视角讲清：

1. 项目背景与真实业务问题
2. 用户与使用场景
3. 产品目标与成功标准
4. 核心方案与系统边界
5. 关键产品决策与取舍
6. 评测、失败归因、落地反馈与下一步

### 视频

- 每个项目只有一个完整演示视频。
- 不要把一个项目拆成六个视频或六段视频进度。
- 未提供视频的项目保留空 `video` 字段；用户提供 MP4 后，将对应相对路径写入该项目的 `video` 字段。
- 六个叙事章节只是产品案例拆解，不得控制视频播放时间、标题、进度或滚动位置。
- 点击章节卡片只在原位置更新下方的讲解与证据列表。

### 逻辑链路图

- 每个项目都必须保留一张非线性的 Mermaid 逻辑链路图。
- 不要退化成长单行、纯线性流程图。
- 图中节点必须可点击。
- 点击节点后，下方详情面板应展示：节点作用、产品思考、演示证据。
- Mermaid 定义与节点说明分别维护在项目对象的 `mermaid` 和 `logicNotes` 字段中。
- 新增节点时，必须同步新增对应的 `logicNotes`，并确保节点 ID 一致。

## 方法页规则

方法页目前由四个阶段组成：

1. Frame：先定义问题，再讨论模型
2. System：把能力拆成可控系统
3. Experience：让过程可见，让关键点可控
4. Evaluate：用失败归因推动迭代

方法页强调 Ryan 如何工作，不要改写成抽象的 AI 科普文章或通用咨询模板。所有内容都应能映射到作品页中的具体案例。

## 关于页规则

- 关于页采用简历 PDF 页面嵌入式展示，而不是长篇个人故事。
- 当前只使用已经能从作品确认的信息：AI Product Manager、Agent 产品化方向、四个项目及相关能力。
- 不要虚构公司名称、任职时间、教育背景、联系方式、奖项、客户或业务指标。
- 用户提供真实简历后，优先保持原 PDF 版式进行展示；如需网页化拆解，再替换或补充完整经历、教育、联系方式与量化结果。
- 关于页与首页共用同一头像资产。

## 内容与数据位置

建筑规范 Agent、建筑生图工作台、DeepSeek Code Agent 三个通用模板项目的数据集中在 `const projects = { ... }` 中。Jammate 的完整案例内容直接位于 `ryan-agent-portfolio.html` 内的 `jammate-case-template`，交互初始化由 `setupJammateCase()` 和 `renderJammateDiagram()` 负责，路由配置位于 `projectRoutes.customCases`。

常用字段：

- `label`、`name`、`headline`、`subheadline`、`summary`
- `role`、`users`、`status`、`focus`
- `stage`、`video`、`next`
- `logicTitle`、`logicDescription`、`logicInitial`
- `mermaid`、`logicNotes`、`chapters`

新增通用模板项目时还需要：

1. 在作品页加入项目入口。
2. 在 `projects` 对象中加入完整数据。
3. 设置正确的 `next` 项目循环。
4. 提供 Mermaid 图、节点说明与六个叙事章节。
5. 验证新 hash 路由可以直接打开。

新增完整案例页时还需要：

1. 将案例 HTML、样式和交互直接整合进 `ryan-agent-portfolio.html`。
2. 在作品页加入项目入口。
3. 在 `projectRoutes.customCases` 中配置对应路由。
4. 验证内嵌案例、返回作品入口、Mermaid 渲染和移动端高度。

## 编码约束

- 保持原生 JavaScript，无额外运行时依赖。
- 主作品集应可直接通过本地静态文件或轻量静态服务打开。
- 使用语义化 HTML、可访问的按钮与链接，并维护 `aria-current`、`aria-pressed` 等状态。
- 修改文件时尽量复用 CSS 变量，避免重复硬编码相近颜色。
- 不要删除视频的 `controls`、`playsinline` 和 `preload="metadata"`。
- 不要移除 Mermaid 的 `securityLevel: "loose"`，节点回调依赖此配置。
- 不要用假数据填补不确定的信息；使用中性占位或等待用户提供。

## 修改后验证

每次修改至少检查：

1. HTML 中的 ID 不重复。
2. 所有经典脚本和模块脚本语法可解析。
3. `#home`、`#work`、`#method`、`#about` 和四个项目路由都能正确激活对应视图。
4. 四个作品卡片的 `--project-hover` 都是 `#3f6fca`。
5. 标题栏不存在 `brand-mark` 图标。
6. 通用模板项目共用主文件中的 `<video>` 元素；Jammate 完整案例可保留自己的演示视频占位，但每个项目只绑定一个视频路径。
7. 章节点击不会调用视频 `currentTime`，也不会滚动到视频区域。
8. 三张通用模板项目 Mermaid 图均能解析，节点点击能更新详情面板；Jammate 内嵌案例的 Mermaid 图也能解析，节点点击能更新详情面板。
9. 桌面端和 680px 以下移动端均无明显溢出。

## 交付方式

完成修改后应交付更新后的 `ryan-agent-portfolio/ryan-agent-portfolio.html`。如果本文件中的规则与用户最新的明确要求冲突，以用户最新要求为准，并同步更新本 `AGENTS.md`。
