# BPS Design System · 设计规范

Version: v0.3.0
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
