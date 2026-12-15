# 六套新模板的制作与验收

2026 年 12 月 15 日，台北时间。按[12 月 14 日的选型](template-research-2026-12-14.md)完成六套主选，保留原顺序和全部 **90 页**。模板库从 87 套、1,334 页增至 **93 套、1,424 页**。页数包含封面变体、分章与结束页。

![六套实际封面](assets/readme/template-gallery-13.png)

| 成品 | 原版 | 页数 | 字体与重点页面 |
|---|---|---:|---|
| [产品路线图](../templates/transit-product-roadmap/template.html) | [Transit Map](https://ppt.lanshuagent.com/29-metro.html) | 11 | Manrope、Noto Sans SC。第 2 页的线路总图和第 6 页的换乘站都能查里程碑，第 7 页是时刻表 |
| [千里江山](../templates/oriental-scroll-exhibition/template.html) | [Oriental](https://ppt.lanshuagent.com/08-oriental.html) | 12 | Ma Shan Zheng、Noto Serif SC、Cormorant Garamond。第 2 页竖排序言，第 4–8 页手卷、挂轴、矿物色和导览图 |
| [Kiln](../templates/kiln-developer-launch/template.html) | [Slides](https://slides.com/official-templates/kiln) | 14 | News Cycle、Lato。第 7、8、14 页保留代码缩进、语法着色、行号或终端窗口，编辑器与代码沿用原系统等宽字体栈 |
| [门店扩张投资评审](../templates/live-investment-model/template.html) | [Live Model](https://ppt.lanshuagent.com/14-live-model.html) | 11 | Instrument Sans、Noto Sans SC、DM Mono。第 3 页调参数，第 6 页点敏感性矩阵，第 9 页试情景，第 10 页看决议 |
| [纸上漫游](../templates/risograph-book-fair/template.html) | [Risograph](https://ppt.lanshuagent.com/18-riso.html) | 10 | Bricolage Grotesque、DM Mono、Noto Sans SC、Noto Serif SC。逐层生成网点、色版与纸纹，重访会更新印次和套准偏移 |
| [Design Pitch Deck](../templates/syne-design-pitch/template.html) | [Pitch](https://pitch.com/templates/Design-Pitch-Deck-0nSSgC0W3aUf5sukm42UkqPX) | 32 | Syne 400、700。保留两种封面、第 11–19 页的品牌设计、工期、可编辑报价表、案例及团队照片 |

## 使用与改稿

每套的 `template.html` 可独立离线打开。方向键翻页，O 切换总览，F 切换全屏。文件路径末尾加 `#6` 可直达第 6 页。当前工作区的 `previews/implementation-2026-12-14/index.html` 可以并排查看原版与成品，从指定页面打开演示。对照图、原站播放器记录和浏览器测试中间文件位于 Git 忽略目录。

- 每页以 `data-layout` 对应 `template.json` 中的 `layouts`，以 `data-slot` 对应本页的 `layout_slots`。共核对 1,315 个槽位。改稿时保留文字节点内的换行、强调和排版容器。
- 路线图先改脚本中的线路、站点和时间数据，再核对图例、卡片和时刻表。底部线路条按页面顺序读取 `data-station`。投资评审先改 `SCEN`、`PDEF`、常量与计算函数，保留数字和图表的数据绑定。
- 书展第 5 页用 `BAR` 生成条形图、总数及各组小计。国家和地区总数在 `copy-9`，境外图例会减去中国大陆这一项。第 8 页依次填写 `copy-11`、`copy-12`、`copy-13` 的两个群体占比和交集占比，均用整数百分比。交集不能超过任何一组，两组合计扣除交集后不能超过 100%。图中圆点和第四项自动更新。换稿时一并核对文案、封面及讲稿。
- 中文模板按 `?` 查看快捷键，输入数字后按回车跳页，`S` 打开带讲稿、下页预览和计时器的本地窗口，首次使用可能需要允许弹窗。`B` 和 `W` 切换黑白屏，`L` 开关激光笔，`D` 开关画笔，`C` 清除当前页批注。删页或调序时同步修改 `deck-notes` 中对应的讲稿。
- 四套中文模板基于原 HTML 适配，保留 44 页讲稿、34 条原有字体声明及其内嵌字库，另用同族字库补常用简繁字。原稿中没有的少见字仍可能回退到系统字体。未引入原站的编辑器、遥控和发布服务。
- 两套英文模板按原版文本、几何位置和样式重建，使用本地导航。Kiln 保留原站 News Cycle 和 Lato 字体文件，Menlo、Courier 及其后备字体取决于操作系统。Design Pitch Deck 使用播放器实际加载的 Syne 拉丁字库，35 份图片素材用于 42 处。小标志保留 PNG，其余素材以最长边不超过 2,560 像素的 WebP 内嵌。第 4、6、9、22、27 页各有一个完全位于画布上方的旧日期，重建时省略了这些不可见副本，原有页眉照常保留。

## 验收依据

[逐页复核记录](template-review-2026-12-15.md)列出实际字体、改稿测试和修复情况。[机器可读验收摘要](template-implementation-2026-12-15.acceptance.json)记录文件哈希、页数、字体、图片、交互和对照结果。

1. `node scripts/validate.mjs` 通过 93 套结构检查，新增六套也通过 JSON Schema 校验。单元测试 46 项通过。新增六套通过 `node scripts/validate-visual.mjs` 的 1280 × 720 检查。
2. 在 macOS Chrome 断网打开全部 90 页，检查截图和布局槽位。46 条字体声明均加载，42 处图片全部解码，外部请求和页面脚本错误均为零。替换标题与 17 字中文样句通过字形来源检查。竖标题、紧行距大字的字形可超出行盒，页面边界检查与原版对照均未发现可见文字被裁掉。
3. 英文两套按原画布坐标核对 467 个可见版面元素、404 处文字与 42 处图片的大小和位置。最大几何差异小于 0.1 像素。中文四套以原文件在同尺寸下的截图比对。将纸上漫游的随机序列固定后再测全部 10 页，每页有变化的像素占比均低于 0.002%。线上播放器控件、图片编码、字体栅格化及动态画面会影响截图。
4. 验证了键盘、点击、合成滑动、总览、页码跳转与刷新、390 × 844 窄屏缩放、单页预览替换和打印页数。另测车站悬停、跨页读数、情景切换、矩阵选点、问题卡复位与翻页重印。门店样例在日均杯量从 420 调到 430 时，月利润从 ¥41,908 变为 ¥44,859，第 4 页保留调整值。该测试只验证交互一致性。未覆盖真实触屏、其他操作系统或其他浏览器。

## 来源与使用范围

各套的 `SOURCE-NOTICES.md` 和 `ASSET-LICENSES/source-register.json` 登记来源及载荷哈希，字体许可同时随 HTML 和 `FONT-NOTICES.txt` 保存。第三方设计、脚本、示例、插图及摄影保留各自权利。[中文来源声明](https://github.com/cclank/lanshu-html-ppt-templates/blob/main/NOTICE.md)尚未给出这四套模板的独立再分发授权。对外发布前应单独核实模板与素材使用许可。

`node scripts/validate-assets.mjs` 通过既有六份清单，其余 87 套含本批六套均未在该工具的评估范围内。示例经营指标、联系方式与演示用命令均需在实际使用前核实。
