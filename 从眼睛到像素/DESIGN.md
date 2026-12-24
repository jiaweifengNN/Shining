# DESIGN.md — 从眼睛到像素

## 全局视觉约定

### 画布
1280×720，padding 60px，内容区 1160×600。

### 配色（深底·科技光）
| 槽位 | Hex | 用途 |
|---|---|---|
| 底色 | `#0A0F1F` | 页面背景 |
| 面板 | `#131C33` | 卡片/容器底 |
| 面板亮 | `#1A2642` | 强调卡底 |
| 边线 | `#26324E` | 1px 分隔线/卡片描边 |
| 主色 | `#4F46E5` | 章节编号、表头底、主色块 |
| 辅色(青) | `#22D3EE` | 眉标、结构标注、数据链路 |
| 强调(琥珀=光) | `#FFB454` | 光/关键数字/结论，全篇唯一高饱和强调色 |
| 正文 | `#DDE4F0` | 主文字 |
| 次级 | `#8A97B0` | muted 说明 |

色彩纪律：主色≤60%，强调(琥珀)≤10%（Hero 页 ≤18%），一页强调处 ≤3 处。禁阴影、禁直角（圆角统一 12px，小元素 6px）。

### 字体
- 全篇：`"Microsoft YaHei", sans-serif`
- 巨型数字：`"Arial", sans-serif` + bold（刻意强调才允许）
- 字号阶梯：封面主标 76 / 章节大字 88(编号 200 半透明) / 巨型数字 96–120 / 页面主标 34 / 卡片小标 22 / 正文 18 / 注释 14–16

### 视觉母题
每页内容页顶部统一：`眉标(14px 青, 字距 3, 大写英文)` + `主标题(34px)` + 其下 1px 贯通细线(#26324E)。页尾不出现页码条（目录/章节/封面/封底无页尾）。

### 配图清单
| 文件 | 等级 | 方式 | 内容 | 使用页 |
|---|---|---|---|---|
| cover.png | L1 | ImageGen | 镜头组剖面 + 金色光路汇聚到传感器，深蓝底，左 1/3 暗部 | P1 封面 |
| obscura.png | L1 | ImageGen | 暗室中小孔投影倒立街景，画师持笔描摹，伦勃朗光 | P8 |
| sensor.png | L1 | ImageGen | CMOS 感光面微距，蓝紫像素阵列 | P11 右下小图/引子 |
| 其余视觉 | — | SVG | 光路图、数据流、流程链、结构化图形 | P4/P11/P12 等 |

## 页面规划（18 页）

| # | type | role/rhythm | layout | visual | visual_role | 标题 | 内容要点 | anti_pattern |
|---|---|---|---|---|---|---|---|---|
| 1 | cover | hero/peak | 满版图+左下渐变蒙层 | cover.png 满版 | anchor | 从眼睛到像素 | 副标：一次成像的完整拆解；说明：光路·数据流·芯片；落款 2026.11 | 禁数据看板上封面 |
| 2 | catalog | valley | 左大字右清单 | — | — | 目录 | 4 章节+页码 | 禁统计块/阅读顺序条 |
| 3 | section | transition | 左超大编号+右标题 | — | — | 01 人肉相机 | 一句概述 | 禁看点列表 |
| 4 | content | supporting/valley | 五段横向流程链(非等宽) | SVG 箭头 | evidence | 画师画一张画=跑完一条成像流水线 | 光→眼→脑→手→纸 五段，各配一句+角色标注；底部结论条 | 禁等宽五栏 |
| 5 | content | supporting/valley | 对照清单(容器内 1px 行线) | — | evidence | 每个器官都有今天的名字 | 6 行：镜头/传感器/ISP/执行器/存储/显示 ↔ 画师↔Pocket 4P | 禁裸表 |
| 6 | content | hero/peak | 对比式巨型数字 | 大数字 10⁷ vs 10 | anchor | 进来一千万，写出去十 | 眼 10⁷bit/s ↔ 手~10bit/s，中间"慢100万倍"；底部结论 | 禁等宽卡片 |
| 7 | section | transition | 同 P3 | — | — | 02 把成像搬出大脑 | 一句概述 | — |
| 8 | content | supporting/valley | 左图右文 6:4 | obscura.png L1 | anchor | 暗箱：光自己会画画 | 小孔成像原理；暗箱把成像交给物理；时间轴 4 节点；结论条 | 禁对半分 |
| 9 | content | supporting/valley | 3×4 演进矩阵(非等宽) | — | evidence | 三次器官移植 | 接收器/编码器/执行器/存储 × 化学/CCD/CMOS；结论条 | 禁等宽网格 |
| 10 | section | transition | 同 P3 | — | — | 03 光在镜头里的 5 厘米 | 一句概述 | — |
| 11 | content | hero/peak | 全宽光路 SVG + 底部五关标注 | SVG 光路 L1 + sensor.png 小图 | anchor | 一束光的五道关 | 镜片组/光圈/IR 滤镜/微透镜+拜耳/光电二极管；像素剖面放大 | 禁 SVG 冒充照片 |
| 12 | content | supporting/valley | 七级纵向清单(行线) | — | evidence | 光子变成视频文件的七步 | 光电转换→电压→ADC→MIPI→ISP→编码→显示/存储，每步带关键数字；结论条 | 禁七栏横排 |
| 13 | content | supporting/valley | 左大卡+右 2×3 小卡(非均分) | — | evidence | 一台口袋相机里的芯片分工 | 传感器双主摄大卡 + SoC/DDR/PMIC/云台MCU/Wi-Fi/OLED；结论条 | 禁等宽卡片 |
| 14 | content | supporting/valley | 左一大卡+右三小卡 | — | evidence | 四个让画面"变好"的技术 | LOFIC 大卡 + 拜耳/PDAF/三轴云台 | 禁 2×2 等分 |
| 15 | section | transition | 同 P3 | — | — | 04 从 1 到 2 | 一句概述 | — |
| 16 | content | supporting/valley | 五行对照表(容器) | — | evidence | 五个角色，逐一对接 | 接收器/编码器/执行器/画布/画笔 × 画师×Pocket 4P×变了什么；结论条 | 禁裸表 |
| 17 | content | hero/peak | 巨型数字+洞察 | 大数字 60亿倍 | anchor | 带宽差了 60 亿倍 | 10bit/s vs 4K/240 原始≈60Gbps；判断：成像从艺术变工程 | 禁多数字并列无主次 |
| 18 | ending | hero/peak | 收束金句+落款 | 深底+光点装饰 | anchor | 把器官换成硅 | 金句 + 落款 | 禁致谢占位 |
