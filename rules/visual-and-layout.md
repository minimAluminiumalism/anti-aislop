---
trigger: model_decision
description: "撰写或修改 HTML 页面、前端组件、SVG/TikZ 架构图表、LaTeX/Markdown 技术报告及数学公式时的排版与符号规范。"
---

# 页面排版、图表与数学公式规范

本规范适用于生成或修改 HTML 网页、交互式可视化组件、SVG / TikZ / Mermaid / Excalidraw 架构图、Markdown 技术报告及 LaTeX 书稿等富格式呈现内容。

---

### VIS-01 版面保持平实技术文档风格，禁止多层卡片与装饰徽章堆砌

- **规则**：页面与报告采用层次扁平、留白合理的平实技术文档排版；禁止多层卡片嵌套卡片（Card-in-Card）、高饱和渐变炫光底色、花哨胶囊状态徽章（Pill Badges）及无实质信息密度的数据装饰框。
- **原因**：多层嵌套边框与彩色胶囊徽章是 AI 生成前端页面与演示文档最显著的模板化噪音，既压缩有效正文阅读宽度，又分散读者对核心技术信息的注意力。
- **对照示例**：

| 错误写法 | 规范写法 |
| --- | --- |
| 外层渐变圆角大卡片内嵌三层阴影子卡片，每个小标题旁挂载彩色圆角胶囊标签与装饰图标 | 使用清晰的标题层级、简洁分割线、单层浅色提示框与标准数据表格组织信息 |

- **核验标准**：检查 DOM 或文档容器嵌套深度，同一视觉区域内带边框与背景色的容器嵌套不超过单层；去除一切纯装饰性彩色徽章。

### VIS-02 圆角容器四边边框须等宽，行内代码不加外边框

- **规则**：凡设置圆角（`border-radius`）的区块容器，四边边框宽度与颜色必须保持一致，严禁将 `border-radius` 与单边加粗边框（如 `border-left: 4px solid ...`）混用；行内代码（`code`）仅使用浅色背景区分，不加外边框，并配置 `box-decoration-break: clone`。
- **原因**：圆角与单边粗边框叠加会在左上、左下弯角接缝处产生刺眼的楔形断裂伪影；行内代码加外边框会显得琐碎拥挤，且缺少 `box-decoration-break: clone` 时跨行折行处会出现背景与内边距裁切残缺。
- **对照示例**：

| 错误写法 | 规范写法 |
| --- | --- |
| `.callout { border-radius: 8px; border: 1px solid #ddd; border-left: 4px solid #2563eb; }` | 方案 A（圆角等宽）：`border-radius: 6px; border: 1px solid #cbd5e1; background: #f8fafc;`；方案 B（直角左线）：`border-radius: 0; border-left: 3px solid #334155;` |
| `code { border: 1px solid #e2e8f0; padding: 2px 4px; }` | `code { background: #f1f5f9; padding: 0.15em 0.35em; border-radius: 4px; box-decoration-break: clone; -webkit-box-decoration-break: clone; }` |

- **核验标准**：检索全部 CSS、内联样式与图形框样式，确认无 `border-radius` 叠加单边异宽边框，确认行内代码未加 `border` 且设置了 `box-decoration-break: clone`。

### VIS-03 图表优先使用中文术语，数学公式统一使用规范上下标

- **规则**：流程图、架构图、时序图、表格表头与小标题统一优先采用准确清晰的中文工程术语（专有组件名或 API 标识符除外）；仅在正式数学推导与定量公式段落中使用规范上下标排版（LaTeX / KaTeX / SVG 上下标），严禁在图表节点或散文正文中混入带下划线的裸 ASCII 伪公式。
- **原因**：在架构框图或普通句子里直接堆砌 `x_actual`、`y_t`、`P(.|x)` 等裸 ASCII 符号，既不像代码标识符又缺乏正式数学排版的清晰度，造成图文符号体系割裂。
- **对照示例**：

| 错误写法 | 规范写法 |
| --- | --- |
| 流程图节点写 `对比 x_gateway 与 x_actual，计算 P(y_t | x)` | 流程图节点写 `比对网关转发报文与实际落地报文，计算当前步条件生成概率`；正式公式段独立使用规范数学排版 $\Pr(y_t \mid x)$ |

- **核验标准**：核查所有图表文本节点、图注与表格单元格，确保无裸露的 `变量_下标` 伪公式字符串与未解释的临时符号缩写。
