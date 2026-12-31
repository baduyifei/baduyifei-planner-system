# BPS Design System · 设计规范

Version: v0.9.0
Date: 2026-12-31

## 01. Design Principles · 设计原则

- Simplicity · 简约
- Restraint · 克制
- Humanism · 人文
- Purity · 纯粹
- Order · 秩序

## 02. Design Standards · 设计规范

以下为规划中的基础规范模块：

- Typography · 字体系统
- Color · 色彩系统
- Spacing · 间距系统
- Grid · 网格系统
- Margin · 页边距系统
- Stroke · 线条系统
- Paper · 纸张系统
- Binding · 装订系统

## 03. Insert Library · 内页版式库

以下为首发版本规划：

- Life Blueprint · 人生蓝图
- Dream List · 梦想清单
- Priority Projects · 重点项目
- Yearly Plan · 年度计划
- Monthly Plan · 月度计划
- Weekly Plan · 每周计划
- Daily Plan · 每日计划
- To-do List · 待办清单
- Ruled Notes · 横线笔记
- Grid Notes · 方格笔记
- Dot Grid Notes · 点阵笔记
- Blank Notes · 空白笔记

## 04. Print Standards · 印刷规范

### Paper Sizes · 纸张规格

| Size Code | Paper Size | Width | Height |
|---|---|---:|---:|
| XL | A4 | 210 mm | 297 mm |
| L | B5 | 179 mm | 252 mm |
| M | A5 | 148 mm | 210 mm |
| S | A6 General | 95 mm | 171 mm |
| XS | A7 Pocket | 81 mm | 120 mm |

首发纸张规格：S · A6 General（95 × 171 mm）。

尺码标识（Size Code）：XL（Extra Large）、L（Large）、M（Medium）、S（Small）、XS（Extra Small）。

BPS 采用以下纸张尺寸定义：

- A4：ISO 216 标准尺寸，210 × 297 mm。
- B5：BPS 自定义尺寸，179 × 252 mm。
- A5：ISO 216 标准尺寸，148 × 210 mm。
- A6 General：对应 Filofax Personal。
- A7 Pocket：对应 Filofax Pocket。

A6 General 和 A7 Pocket 为 BPS 自定义规格名称。

具体印刷参数、装订孔位与双面打印规范将在设计和实物验证后确定。

## Typography System · 字体系统

### Font Family · 字体家族

| Token | Font Family |
|---|---|
| font-family-latin | Inter |
| font-family-cjk | Noto Sans SC |

### Font Weight · 字重

| Token | Weight |
|---|---:|
| regular | 400 |
| medium | 500 |
| semibold | 600 |

### Type Scale · 字号系统

| Token | Size | Weight |
|---|---:|---:|
| 2xl | 24 pt | 600 |
| xl | 18 pt | 600 |
| lg | 14 pt | 600 |
| base | 10 pt | 500 |
| sm | 8 pt | 400 |
| xs | 6 pt | 400 |

### Typography Mapping · 多尺码适配

| Role | XL | L | M | S | XS |
|---|---:|---:|---:|---:|---:|
| Cover Title | 24 pt | 24 pt | 24 pt | 18 pt | 14 pt |
| Section Title | 18 pt | 18 pt | 18 pt | 14 pt | 14 pt |
| Page Title | 18 pt | 18 pt | 14 pt | 14 pt | 14 pt |
| Module Title | 10 pt | 10 pt | 10 pt | 10 pt | 8 pt |
| Functional Label | 8 pt | 8 pt | 8 pt | 8 pt | 8 pt |
| Brand Identity | 6 pt | 6 pt | 6 pt | 6 pt | 6 pt |
| Footer | 6 pt | 6 pt | 6 pt | 6 pt | 6 pt |

### Typography Principles · 排版原则

- 使用 pt 作为印刷字号单位。
- 页面主标题采用 SemiBold 600。
- 保留顶部 BADUYIFEI 品牌标识。
- 保留底部纸张尺码及规格标识。
- 不通过整体等比例缩放适配不同纸张。
- 根据纸张尺寸调整布局与信息密度。
- 优先保证阅读清晰度及有效书写空间。
- 6 pt 辅助文字须通过实际打印验证。

## Color System · 色彩系统

### Color Principles · 色彩原则

- Monochrome First · 单色优先。
- Humanistic Minimalism · 人文极简主义。
- 继承 BDS 基础中性色及强调色。
- 默认采用 Neutral 中性色模式。
- 优先保证阅读清晰度及手写内容的辨识度。
- 减少不必要的背景铺色与墨水消耗。
- 保留纸张本色，不印刷页面背景色。

### Primitive Color Tokens · 原始色彩令牌

#### Neutral Palette · 中性色板

| Token | Color Name | HEX |
|---|---|---|
| bg-1 | Warm White · 微暖白 | #F8F8F7 |
| bg-2 | Paper White · 素纸白 | #EFEFEC |
| bg-3 | Clay White · 陶泥白 | #E8E7E3 |
| ui-1 | Mist Gray · 薄雾灰 | #E3E2DE |
| ui-2 | Linen Gray · 亚麻灰 | #D5D4CF |
| ui-3 | Sandstone Gray · 砂岩灰 | #C4C2BC |
| tx-1 | Light Text Gray · 浅文字灰 | #9B9992 |
| tx-2 | Graphite Gray · 石墨灰 | #706E68 |
| tx-3 | Charcoal Black · 炭墨黑 | #292824 |

#### Accent Palette · 强调色板

| Token | Color Name | HEX |
|---|---|---|
| red | Cinnabar Red · 朱砂红 | #A04747 |
| orange | Terracotta Orange · 陶土橙 | #A54D32 |
| yellow | Oat Yellow · 燕麦黄 | #8A6B29 |
| green | Moss Green · 苔藓绿 | #52683B |
| teal | Pine Teal · 雾松青 | #4B6E6A |
| blue | Mist Blue · 雾霭蓝 | #4D6E95 |
| purple | Lavender Purple · 薰衣草紫 | #6B5CA3 |
| pink | Rose Pink · 蔷薇粉 | #B66B86 |
| brown | Coffee Brown · 咖啡棕 | #6C4A3B |

### Semantic Color Tokens · 语义色彩令牌

| Token | HEX | Usage |
|---|---|---|
| paper-bg | #FFFFFF | 纸张背景预览，不印刷背景 |
| text-primary | #292824 | 主要文字 |
| text-secondary | #706E68 | 次要文字 |
| text-tertiary | #9B9992 | 辅助文字 |
| rule-strong | #292824 | 主分隔线 |
| rule-writing | #D9D9D9 | 书写辅助线 |
| rule-grid | #D5D4CF | 网格线 |
| rule-subtle | #E3E2DE | 弱分隔线 |

### Print Modes · 印刷色彩模式

| Mode | Description | Status |
|---|---|---|
| Monochrome | 纯黑白模式 | Optional |
| Neutral | 中性色模式 | Default |
| Accent | 强调色模式 | Optional |

- Monochrome：使用黑色及中性灰阶。
- Neutral：使用 BDS 中性色。
- Accent：使用选定的 BDS 强调色突出标题或分类。
- 三种模式共用相同的排版结构。

### Writing Rule · 书写辅助线

- 默认黑色浓度：15%。
- 白色背景下的 RGB 等效灰色：#D9D9D9。
- 支持根据实际打印效果调整。
- 支持纯黑墨输出时使用 15% K。
- RGB 与 CMYK 输出效果须分别验证。
- 浅色线条及辅助文字须通过实际打印验证。

## Spacing System · 间距系统

### Spacing Principles · 间距原则

- 使用 mm 作为纸质排版间距单位。
- Base Unit · 基础间距单位：2 mm。
- Micro Unit · 精细间距单位：1 mm。
- 保持视觉秩序、合理留白与有效书写空间。
- 不通过整体等比例缩放适配不同纸张。
- 根据纸张尺寸调整区块间距与信息密度。
- 书写行距独立于基础间距系统。
- 五种纸张规格采用统一的默认书写行距。

### Primitive Spacing Tokens · 原始间距令牌

| Token | Value |
|---|---|
| space-0 | 0 mm |
| space-1 | 1 mm |
| space-2 | 2 mm |
| space-4 | 4 mm |
| space-6 | 6 mm |
| space-8 | 8 mm |
| space-12 | 12 mm |
| space-16 | 16 mm |
| space-24 | 24 mm |
| space-32 | 32 mm |

### Semantic Spacing Tokens · 语义间距令牌

以下默认值以 S · A6 General 首发规格为基准。

| Token | Value | Usage |
|---|---|---|
| gap-brand-title | 8 mm | 品牌标识与标题 |
| gap-title-rule | 4 mm | 标题与主分隔线 |
| gap-rule-content | 8 mm | 主分隔线与正文 |
| gap-element | 2 mm | 关联元素间距 |
| gap-group | 8 mm | 内容组间距 |
| gap-section | 12 mm | 内容区块间距 |
| gap-content-footer | ≥12 mm | 正文与页脚最小间距 |

### Writing Pitch · 书写行距

| Token | Name | Value |
|---|---|---|
| pitch-extra-compact | Extra Compact · 超紧凑 | 4 mm |
| pitch-compact | Compact · 紧凑 | 5 mm |
| pitch-regular | Regular · 常规 | 6 mm |
| pitch-standard | Standard · 标准 | 7 mm |
| pitch-comfortable | Comfortable · 舒适 | 8 mm |
| pitch-spacious | Spacious · 宽松 | 10 mm |

- 默认书写行距：8 mm。
- 书写行距定义为相邻书写辅助线之间的垂直距离。
- 五种纸张规格统一采用 8 mm 默认书写行距，不随纸张尺寸等比例缩放。
- 根据内页功能选择其他书写行距。
- 实际书写舒适度须通过打印测试验证。

### Five-size Spacing Mapping · 五级尺码间距映射

单位：mm。

| Token | XL | L | M | S | XS |
|---|---|---|---|---|---|
| gap-brand-title | 12 | 12 | 8 | 8 | 6 |
| gap-title-rule | 4 | 4 | 4 | 4 | 4 |
| gap-rule-content | 12 | 12 | 8 | 8 | 6 |
| gap-element | 2 | 2 | 2 | 2 | 2 |
| gap-group | 12 | 12 | 8 | 8 | 6 |
| gap-section | 16 | 16 | 12 | 12 | 8 |
| pitch-comfortable | 8 | 8 | 8 | 8 | 8 |
| gap-content-footer | ≥16 | ≥16 | ≥12 | ≥12 | ≥8 |

### Spacing Implementation · 间距实现规范

- 原始间距令牌作为基础物理长度。
- 语义间距令牌根据纸张尺码映射至原始间距令牌。
- 元素间距以相邻布局盒边界之间的距离计算。
- 书写行距以相邻书写线中心之间的距离计算。
- 正文与页脚间距为最小安全距离。
- 页边距、装订留白与网格参数由独立规范定义。
- 所有物理间距须在实际尺寸打印条件下验证。

## Grid System · 网格系统

### Grid Principles · 网格原则

- 使用 mm 作为网格物理尺寸单位。
- 五种纸张规格共用基础网格间距。
- 不通过整体等比例缩放适配不同纸张。
- 根据有效内容区域调整网格数量。
- 优先保证书写舒适度与视觉秩序。
- 网格线不得干扰主要书写内容。

### Grid Types · 网格类型

| Type | Name | Default Pitch | Status |
|---|---|---|---|
| ruled | Ruled · 横线网格 | 8 mm | Confirmed |
| square | Square · 方格网格 | 5 mm | Provisional |
| dot | Dot · 点阵网格 | 5 mm | Provisional |
| blank | Blank · 空白内页 | N/A | Defined |
| column | Column · 分栏网格 | Adaptive | Defined |
| modular | Modular · 模块网格 | Adaptive | Defined |

### Grid Tokens · 网格令牌

| Token | Value | Status |
|---|---|---|
| grid-ruled-pitch | 8 mm | Confirmed |
| grid-square-pitch | 5 mm | Provisional |
| grid-dot-pitch | 5 mm | Provisional |
| grid-ruled-density | 15% | Confirmed |
| grid-ruled-color | rule-writing | Confirmed |

### Ruled Grid · 横线网格

- 默认书写行距：8 mm。
- 默认黑色浓度：15%。
- RGB 等效灰色：#D9D9D9。
- 纯黑墨输出目标：15% K。
- 引用 Spacing System 的 pitch-comfortable。
- 引用 Color System 的 rule-writing。
- 行距以相邻横线中心之间的距离计算。

### Five-size Grid Mapping · 五级尺码网格映射

| Token | XL | L | M | S | XS |
|---|---|---|---|---|---|
| grid-ruled-pitch | 8 | 8 | 8 | 8 | 8 |
| grid-square-pitch | 5 | 5 | 5 | 5 | 5 |
| grid-dot-pitch | 5 | 5 | 5 | 5 | 5 |
| grid-ruled-density | 15% | 15% | 15% | 15% | 15% |

间距单位为 mm。方格与点阵间距暂定。

### Grid Implementation · 网格实现规范

- 网格须限制在有效内容区域内。
- 方格的水平与垂直间距保持一致。
- 点阵的水平与垂直间距保持一致。
- 不拉伸网格以填满剩余空间。
- 分栏与模块根据内页功能定义。
- 页边距与装订留白由独立规范定义。
- 线条粗细与点阵直径由后续规范定义。
- 所有网格须通过实际尺寸打印验证。

## Margin System · 页边距系统

### Margin Principles · 页边距原则

- 使用 mm 作为页边距物理尺寸单位。
- 采用紧凑型页边距设计。
- 优先保证有效书写空间。
- 保留必要的装订安全空间。
- 不通过整体等比例缩放适配不同纸张。
- 页边距包含页面所有内容的外部留白。
- 品牌标识、标题、正文及页脚均位于有效内容区域内。

### Margin Tokens · 页边距令牌

| Token | Name |
|---|---|
| margin-top | Top · 顶部边距 |
| margin-bottom | Bottom · 底部边距 |
| margin-inner | Inner · 装订侧边距 |
| margin-outer | Outer · 外侧边距 |

### Five-size Margin Mapping · 五级尺码边距映射

单位：mm。

| Token | XL | L | M | S | XS |
|---|---|---|---|---|---|
| margin-top | 10 | 8 | 6 | 5 | 5 |
| margin-bottom | 10 | 8 | 6 | 5 | 5 |
| margin-inner | 15 | 12 | 12 | 10 | 10 |
| margin-outer | 10 | 8 | 6 | 5 | 5 |
| Status | Provisional | Provisional | Provisional | Confirmed | Provisional |

- S 尺码页边距为已确认设计参数。
- 其他四种尺码的边距暂定。
- 所有尺码均须通过实际打印及装订验证。

### Mirrored Margins · 镜像页边距

- 使用 Inner 和 Outer 逻辑边距。
- Recto 正面：左侧为 Inner，右侧为 Outer。
- Verso 反面：左侧为 Outer，右侧为 Inner。
- 双面打印时保持装订侧边距镜像对应。
- 顶部与底部边距不随正反面改变。

### Content Area · 有效内容区域

- Content Width = Paper Width - Inner - Outer。
- Content Height = Paper Height - Top - Bottom。
- Content Area = Content Width × Content Height。
- S 尺码有效内容区域：80 × 161 mm。
- S 尺码有效内容面积：12880 mm²。
- S 尺码有效内容面积占比：79.29%。

### Margin Implementation · 页边距实现规范

- 网格不得超出有效内容区域。
- 保持默认 8 mm 书写行距。
- 保持默认 15% 横线黑色浓度。
- 装订孔位及孔径由 Binding System 独立定义。
- 页边距须满足实际打印机的可打印区域要求。
- 不得通过自动缩放改变内页实际物理尺寸。
- 装订安全性须通过实际打孔及翻页验证。


## Stroke System · 线条系统

### Stroke Principles · 线条设计原则

- 使用 pt 作为印刷线宽单位。
- 使用 mm 作为点阵直径单位。
- 五种纸张规格统一采用相同的物理线宽。
- 不随纸张尺寸等比例缩放。
- 通过线宽建立清晰的视觉层级。
- 书写辅助线不得干扰手写内容。
- 线宽、颜色、浓度与间距由对应系统独立管理。

### Stroke Scale · 线宽等级

| Token | Name | Value |
|---|---|---|
| stroke-hairline | Hairline · 极细 | 0.25 pt |
| stroke-thin | Thin · 细线 | 0.50 pt |
| stroke-regular | Regular · 常规 | 0.75 pt |
| stroke-medium | Medium · 中等 | 1.00 pt |
| stroke-strong | Strong · 粗线 | 1.50 pt |
| stroke-bold | Bold · 加粗 | 2.00 pt |

### Semantic Stroke Tokens · 语义线条令牌

| Token | Usage | Value |
|---|---|---|
| stroke-heading | 标题分隔线 | 1.00 pt |
| stroke-section | 区块分隔线 | 0.75 pt |
| stroke-writing | 书写辅助线 | 0.50 pt |
| stroke-grid | 方格线 | 0.25 pt |
| stroke-table | 表格线 | 0.50 pt |
| stroke-checkbox | 复选框边线 | 0.75 pt |
| stroke-subtle | 弱分隔线 | 0.25 pt |

### Stroke Styles · 线条样式

| Style | Description |
|---|---|
| Solid | 实线 |
| Dashed | 虚线 |
| Dotted | 点线 |

- 默认线型为 Solid 实线。
- 虚线及点线根据内页功能选择。
- 虚线与点线的具体节奏参数暂不锁定。
- 点线与点阵网格为不同的视觉元素。

### Dot Diameter · 点阵直径

| Token | Value |
|---|---|
| dot-diameter | 0.50 mm |

- 默认点阵直径为 0.50 mm。
- 五种纸张规格保持一致。
- 点阵间距由 Grid System 定义。
- 点阵颜色与浓度由对应色彩及网格规范定义。

### Five-size Stroke Mapping · 五级尺码线宽映射

线宽单位为 pt，点阵直径单位为 mm。

| Token | XL | L | M | S | XS |
|---|---|---|---|---|---|
| stroke-heading | 1 | 1 | 1 | 1 | 1 |
| stroke-section | 0.75 | 0.75 | 0.75 | 0.75 | 0.75 |
| stroke-writing | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| stroke-grid | 0.25 | 0.25 | 0.25 | 0.25 | 0.25 |
| stroke-table | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| stroke-checkbox | 0.75 | 0.75 | 0.75 | 0.75 | 0.75 |
| stroke-subtle | 0.25 | 0.25 | 0.25 | 0.25 | 0.25 |
| dot-diameter | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |

### Stroke Implementation · 线条实现规范

- 默认标题分隔线宽：1.00 pt。
- 默认书写辅助线宽：0.50 pt。
- 默认点阵直径：0.50 mm。
- 保持默认 8 mm 书写行距。
- 保持默认 15% 横线黑色浓度。
- 线条不得超出有效内容区域。
- 优先采用矢量方式输出线条与点阵。
- 所有线条及点阵须通过实际尺寸打印验证。
- 0.25 pt 细线及浅色线须重点验证印刷清晰度。

## Binding System · 装订系统

### Binding Principles · 装订原则

- 装订规格与纸张规格独立定义。
- 使用 mm 作为装订参数及孔位坐标单位。
- 装订孔不得侵入有效内容区域。
- 双面内页采用镜像装订布局。
- 装订参数须通过实际活页夹、打孔器及纸张验证。
- 未验证的装订规格不得标记为正式兼容。

### Binding Tokens · 装订令牌

以下为 S 尺码 Personal 六孔装订候选参数。

| Token | Description | Value |
|---|---|---|
| binding-hole-count | 装订孔数量 | 6 |
| binding-hole-diameter | 装订孔直径 | 5.5 mm |
| binding-hole-offset | 孔中心距纸边 | 5 mm |
| binding-group-pitch | 组内孔距 | 19 mm |
| binding-group-gap | 两组最近孔中心距 | 50.8 mm |
| binding-total-span | 总中心跨度 | 126.8 mm |
| binding-margin | 装订侧边距 | 10 mm |
| binding-edge-clearance | 孔边至纸边余量 | 2.25 mm |
| binding-content-clearance | 孔边至内容区余量 | 2.25 mm |

### Binding Profiles · 装订配置

| Size | Paper | Binding Profile | Status |
|---|---|---|---|
| XL | A4 | TBD | Planned |
| L | B5 | TBD | Planned |
| M | A5 | Six-ring | Candidate |
| S | A6 General | Personal Six-ring | Pending Physical Validation |
| XS | A7 Pocket | Pocket Six-ring | Candidate |

### S-size Hole Coordinates · S 尺码孔位坐标

- 纸张尺寸：95 × 171 mm。
- 坐标原点：纸张左上角。
- X 轴向右，Y 轴向下。
- 六孔整体垂直居中。
- 相邻孔距：19 / 19 / 50.8 / 19 / 19 mm。
- 正面左侧装订，背面右侧装订。
- 坐标单位：mm。

| Hole | Front X | Back X | Y |
|---|---|---|---|
| 01 | 5 | 90 | 22.1 |
| 02 | 5 | 90 | 41.1 |
| 03 | 5 | 90 | 60.1 |
| 04 | 5 | 90 | 110.9 |
| 05 | 5 | 90 | 129.9 |
| 06 | 5 | 90 | 148.9 |

### Binding Implementation · 装订实现规范

- 装订孔位与页边距分别管理。
- 装订侧边距引用 Margin System。
- 装订孔位不得随纸张等比例缩放。
- 正反面孔位须保持物理重合。
- 孔位预览与打印辅助标记须独立控制。
- 默认成品内页不打印装订孔辅助标记。
- 实际打印须采用 100% 原始尺寸。
- 孔径、孔距及边缘余量须通过实物验证。
- 其他尺码的装订参数后续独立定义。

### Validation Status · 验证状态

- 设计参数：Confirmed。
- 几何计算：Verified。
- 实际打印：Pending。
- 打孔测试：Pending。
- 活页夹兼容性：Pending。
- 翻页及装订耐久性：Pending。
