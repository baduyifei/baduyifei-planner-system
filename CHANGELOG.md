# Changelog

All notable changes to this project will be documented in this file.

## [0.4.0] — 2026-12-31

### Added

- 建立单色优先的印刷色彩原则。
- 引入 BDS 九种基础中性色及九种强调色。
- 建立十八种原始色彩令牌。
- 建立八种语义色彩令牌。
- 建立 Monochrome、Neutral、Accent 三种印刷色彩模式。
- 确立 Neutral 为默认色彩模式。
- 确立书写辅助线初始黑色浓度为 25%，RGB 等效色为 #BFBFBF。
- 建立保留纸张本色、不印刷页面背景的原则。
- 定义 paper-bg、text-primary、text-secondary、text-tertiary、rule-strong、rule-writing、rule-grid、rule-subtle 八种语义角色。
- 纯黑墨输出目标为 25% K；RGB 与 CMYK 输出及浅色线条、辅助文字须分别进行实际打印验证。

## [0.3.0] — 2026-12-31

### Added

- 建立中英文字体家族规范：Inter、Noto Sans SC。
- 建立 400、500、600 三级字重规范。
- 建立 6、8、10、14、18、24 pt 六级字号令牌。
- 建立七种语义排版角色。
- 建立五级尺码字体映射规范。
- 确立品牌标识、页面标题及页脚规格标识的排版原则。
- 新增 XL · A4（210 × 297 mm）纸张规格。

- 定义封面、章节、页面、模块标题及功能标签、品牌标识、页脚七种角色；保留顶部品牌及底部规格标识。
- 禁止整体等比例缩放，按尺码调整布局及信息密度；6 pt 辅助文字待实际打印验证。

### Changed

- 将四级纸张尺码体系扩展为 XL、L、M、S、XS 五级体系。

## [0.2.0] — 2026-12-31

### Added

- 建立 L、M、S、XS 四级纸张尺码体系。
- 定义各尺码的名称、物理宽度及高度。
- 明确 ISO 标准尺寸与 BPS 自定义尺寸的区别。
- 建立纸张规格与尺码标识规范。

- 定义 L · B5（179 × 252 mm）、M · A5（148 × 210 mm）、S · A6 General（95 × 171 mm）、XS · A7 Pocket（81 × 120 mm）；B5 为自定义尺寸，A5 为 ISO 216 尺寸，后两者为 BPS 自定义名称，对应 Personal 与 Pocket。

### Changed

- 将首发规格 Personal 正式命名为 S · A6 General，保持 95 × 171 mm 物理尺寸不变。
- 将原始纸张规划调整为四级尺码体系。

## [0.1.0] — 2026-12-31

### Added

- 创立 Baduyifei Planner System（BPS）。
- 确立 Humanistic Minimalism 人文极简主义设计方向。
- 确立简约、克制、人文、纯粹、秩序五项设计原则。
- 建立设计规范、内页版式库、印刷规范三大系统模块。
- 建立八项基础设计规范的规划框架。
- 建立十二种首发内页版式的规划清单。
- 确立 Personal（95 × 171 mm）为首发纸张规格。
- 建立 README、DESIGN、CHANGELOG、VERSION 及 Git 忽略规则。
- 明确 BPS 继承 BDS 设计原则与视觉语言；印刷参数、孔位及双面打印规范待设计和实物验证。
- 规划人生蓝图、梦想清单、重点项目、年/月/周/日计划、待办及横线/方格/点阵/空白笔记。
- Git 忽略规则包括 `.DS_Store`、`.AppleDouble`、`.LSOverride`、`Thumbs.db`、`*.tmp`、`*.swp`。
