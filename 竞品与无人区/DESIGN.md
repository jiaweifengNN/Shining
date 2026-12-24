# DESIGN · 竞品与无人区（第三章）

## 定位
《从像素到事件》续章：竞品调研。9 页紧凑叙事，无目录页，用眉标分节。

## 视觉规范（与前两稿完全一致）
- 画布 1280×720，padding 60px
- 底色 `#0A0F1F` / 面板 `#131C33` / 面板亮 `#1A2642` / 边线 `#26324E` / 分隔 `#33405E`
- 主色 `#4F46E5` / 辅色青 `#22D3EE` / 强调琥珀 `#FFB454` / 绿（验证/OK）`#1D9E75` / 红（删除/风险）`#D85A30`
- 正文 `#DDE4F0` / 次级 `#8A97B0` / 浅正文 `#AEB9CE`
- 字体 Microsoft YaHei；巨型数字 Arial bold
- 母题：眉标 14px 青 letterSpacing 4 + 主标题 34px + 1px 贯通线
- 结论条：底 `rgba(255,180,84,0.10)` + 1px `rgba(255,180,84,0.35)` 边 + 圆角 12 + 18px

## 铁律（本项目已验证）
- SVG 只用于纯图形；**带文字的图一律 Box+Text**
- SVG `<text>` 内禁 `<` `>` `&`
- 定位图（P3）用 Box 绝对定位画散点，不用 SVG
- 验收只认 OOXML 解包计数，不认 ViewImage

## 页面结构
1. 封面（cover.png）
2. 问题与三答案
3. 定位图 Hero（Box 绝对定位散点图）
4. Looki L1（参数 + 验证/未做）
5. Meta 超级感知 + LUCI Pin（两路线分叉）
6. 硅片与标准（ST / Prophesee / MPEG FCM）
7. Narrative Clip 三死因
8. 三个判断
9. 封底（ending.png）
