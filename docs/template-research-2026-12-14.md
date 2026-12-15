# 新模板选集 · 2026 年 12 月 14 日

> 12 月 15 日更新　六套主选已完成入库，详见[制作与验收记录](template-implementation-2026-12-15.md)。以下为选型当时的研究记录。

建议本批选 **6 套，共 90 页**。如果分两次做，先做产品路线图、千里江山和 Kiln。三套分别解决跨团队依赖、中文竖排和代码变更说明，合计 37 页。第二组补充现场测算、活动提案和设计报价。

本地研究材料保存在 `previews/research-2026-12-14/`，其中 `index.html` 可逐页比较，`shortlist.jpg` 汇总六套封面与关键内页。仓库中可查看[六套成品与验收结果](template-implementation-2026-12-15.md)。

比较页可切换封面与内页、跳转重点页、按方向键翻页、查看同类方案和两组交互实测。图片为来源演示截图，保存在当前工作区的 Git 忽略目录。下表的原始链接可独立使用。研究没有向模板库新增文件，基线仍为 87 套、1,334 页。

## 六套主选

| 顺序 | 来源演示 | 页数 | 最值得看的内页 | 选择理由 | 主要代价 |
|---|---|---:|---|---|---|
| 1 | [产品路线图 · Transit Map](https://ppt.lanshuagent.com/29-metro.html) | 11 | 2、6、7、9 | 一张线网同时表达产品线、共用节点和顺序。关联的时刻表和施工公告能讲清延期影响 | 站名、节点和日期要跨页一致，密集标签要防碰撞 |
| 2 | [千里江山 · Oriental](https://ppt.lanshuagent.com/08-oriental.html) | 12 | 2、4–8、11 | 竖排、手卷、挂轴、颜料和展厅动线各自承载内容，视觉辨识度最高 | 竖排容量有限，题材和插画需要共同设计 |
| 3 | [Kiln · Slides](https://slides.com/official-templates/kiln) | 14 | 3、7–11 | 先用代码增删行讲问题，再用配置和前后对照讲改法，最后给出指标与版本计划 | 长代码需要拆页，样例命令与指标需核实 |
| 4 | [门店扩张投资评审 · Live Model](https://ppt.lanshuagent.com/14-live-model.html) | 11 | 3–6、8–10 | 改动一处输入，利润、盈亏平衡和决策依据跟着变。最能发挥浏览器的交互优势 | 需另行验证业务公式、异常输入及打印状态 |
| 5 | [纸上漫游 · Risograph](https://ppt.lanshuagent.com/18-riso.html) | 10 | 4–9 | 双色印刷贯穿展区图、议程、受众交集和票种。换掉活动名称后仍有结构可用 | 细网点投影与套印效果需要复核，交集必须与数据一致 |
| 6 | [Design Pitch Deck · Pitch](https://pitch.com/templates/Design-Pitch-Deck-0nSSgC0W3aUf5sukm42UkqPX) | 32 | 11、15–17、20–21、24、28 | 从视觉方向延伸到工期、费用和团队。提案后半段仍保持很强的排版质量 | 依赖成组摄影，宽体大写标题换中文后要重新核对断行 |

排序针对当前库。先看一套设计在流程、表格、长正文和数据页上是否成立，再看它能否补出现库缺少的表达方式，最后比较替换内容、字体和图形的工作量。页数包括封面变体、章节和结尾，不按独立布局计分。

## 为什么先做这三套

### 1. 产品路线图让依赖关系变得可读

现库的 `product-roadmap-infographics` 已有泳道、甘特和依赖图。这套多了从全局到执行的连续阅读方式。第 2 页给出五条线路，第 6 页能沿一个交点查到上游、下游、缓冲季度和风险，第 7 页按季度列发布，第 9 页说明哪段会延期、由谁处理。对多产品协作，这四页比单独一张总览更有价值。

对比 [Slides Transit](https://slides.com/official-templates/transit) 的 17 页，后者更适合单项目分期。中文版本让同一条线路在不同页面始终代表同一业务，适合同时推进平台、硬件与生态的团队。建议用一份里程碑清单驱动各页。字体为 Manrope 和 Noto Sans SC。

### 2. 千里江山提供一套真正围绕中文设计的版式

`bilingual-editorial` 的强项是中英对读。千里江山的第 2 页把序言竖排，第 4 页由右向左展卷，第 5 页让四根挂轴分担章节，第 6 页沿画面逐段读。第 7 页把颜料做成材料说明，第 8 页转向展厅路线，第 11 页安排工期。即使拿掉封面，也能认出整套设计。

适合展览、工艺、文化品牌或出版企划。字体应保留 Noto Serif SC、Ma Shan Zheng 和 Cormorant Garamond 的不同作用。画面是矢量示意，正式讲解具体藏品时需核对图像依据。第 4–6 页有较慢的展开动画，本次等到画面稳定后重新截图。

### 3. Kiln 让代码本身参与讲解

逐套看了现有 `layouts`，有 23 套出现 timeline，4 套出现 terminal，没有名称包含 code 的布局。HTML 中 `circuit-tech-dark` 和 `retro-analog-brutalist` 确实已有命令示例。本次缺口在于连续讲清配置、改动、结果和版本演进。

Kiln 的第 3 页是增删两行的论点，第 7 页是配置，第 8 页并排比较，第 10 页按版本排时间，第 11 页用更新日志组织功能。News Cycle、Lato 和系统等宽字体分工清楚，基本不依赖摄影。与 [Blueprint](https://slides.com/official-templates/blueprint) 相比，讲解开发工具时更直观。若目标是架构评审，Blueprint 的请求路径、事件契约和方案比较更合适。

## 第二组三套的实施判断

- **门店扩张投资评审**。与 `finance-startup-statements` 的情景表相比，它允许听众当场追问。离线 Chrome 实测，第 3 页切换悲观与基准情景后，示例月利润分别显示 12,422 元和 41,908 元。在基准情景下把日均杯量从 420 调到 430，第 3 页显示 44,859 元，第 4 页仍保留 430 杯，超出盈亏平衡点的幅度由 51% 变为 55%。这验证了演示联动，未审计财务公式。建议把输入、计算和结论分别建模。字体为 Instrument Sans、DM Mono 和 Noto Sans SC。
- **纸上漫游**。与 `lumenfield-festival` 相比，增量在印刷方法本身参与信息表达。第 6 页分色后套印，第 8 页用重叠颜色解释两类受众的交集，第 9 页票券直接承担定价。字体为 Bricolage Grotesque、DM Mono、Noto Sans SC 和 Noto Serif SC。正式替换时保留文字可编辑性，数据变化要同步重算点阵。
- **Design Pitch Deck**。与 `bakken-case-study` 偏重交付过程不同，这套在签约前就把设计方向和成本说清楚。第 20 页阶梯排期接第 21 页预算，四个分项能加总到表内示例总价。Syne 宽体字与大留白使黑白页面保持辨识度。页码按播放器顺序，源稿前两页为封面变体。应另备一组风格一致的产品照。

## 三套备选，共 33 页

| 来源演示 | 页数 | 何时优先选它 | 暂列备选的原因 |
|---|---:|---|---|
| [独居时代 · Morphing Data](https://ppt.lanshuagent.com/11-morph.html) | 10 | 同一总体按年龄、区域、消费等角度重新分组。重点看 2、3、5、7、9、10 页 | 点阵总数、分组、权重和预测增量高度关联，换数据需要重算。示例统计未核验 |
| [子午 · Globe Narrative](https://ppt.lanshuagent.com/20-globe.html) | 12 | 地域关系决定叙事时。第 3 页全网，第 4–7 页分区，第 9 页跨时区值守 | 分区页复用同一构图，航线、坐标、时区须按真实业务重建 |
| [光的折射 · Chalkboard](https://ppt.lanshuagent.com/23-chalkboard.html) | 11 | 需要课堂实验和当场练习。第 7 页鼠标调整入射角 45° → 25°，显示折射角 32.1° → 18.5°。第 9 页第一题可揭晓答案 | 滑块聚焦时按右方向键会误翻到第 8 页。复用时应隔离表单键盘事件，按课程重做实验图 |

## 取舍与证据范围

共检查 **36 套的 490 个不同来源页面**，其中 **21 套、388 页**有全套截图并看过逐页缩略总览。另 15 套只比较了 102 页。重复采样同一页仅计一次。密集页和交互另查原图、页面文字、控件或字体。研究范围不包含逐像素还原、商业指标审计或跨平台成品验收。

| 来源 | 初筛 | 全套检查 | 只检查部分页面 |
|---|---|---|---|
| [Slides](https://slides.com/templates) | 41 个入口，排除库内 5 个同源，读了 36 套结构 | 8 套、149 页。Kiln、Blueprint、Transit、[Telemetry](https://slides.com/official-templates/telemetry)、[Segment](https://slides.com/official-templates/segment)、[Margin](https://slides.com/official-templates/margin)、[Prose](https://slides.com/official-templates/prose)、[Sundown](https://slides.com/official-templates/sundown) | 10 套、60 页。Aurora、Contour、Exhibit、Exposure、Fathom、Halftone、Isometric、Orbit、Sprig、Terminal |
| [Pitch](https://pitch.com/templates) | 153 条记录，136 个不同的规范链接标识，查看 54 张展示图 | 4 套、139 页。Design Pitch Deck、[Architecture Portfolio](https://pitch.com/templates/Architecture-Portfolio-41o1nN2XeYkt4qrY950iijRR)、[SEO Report](https://pitch.com/templates/SEO-Report-5xZdZD0FvgdS4mRDru3m5fGW)、[Event Report](https://pitch.com/templates/Event-Report-0yCBRF5vuG4d4XHvn72Bx4Yy) | 5 套、42 页。Release Notes、Industrial Design Portfolio、1984、Usability Testing Report、Year in Review |
| [岚叔 HTML 模板](https://github.com/cclank/lanshu-html-ppt-templates) | 30 张封面，另横向看了 [Awesome HTML Slides](https://github.com/ideaforceai-sys/awesome-html-slides) 的 5 张中文封面 | 9 套、100 页。主选 4 套、备选 3 套，另有[学术答辩](https://ppt.lanshuagent.com/21-academic.html)与[澜舟周报](https://ppt.lanshuagent.com/26-newspaper.html) | 仅看封面的方案不计入 36 套 |

几个接近入选的方向。Telemetry 的看板、阈值和查询页很完整，但与现有深色技术风格重叠。Margin 的公式、例题与测验连续，适合通用课件，有几页保留图片占位。Architecture Portfolio 的橙黑分章出色，价值更依赖成组建筑摄影。Event Report 虽有 61 页，第 2–5 页侧重模板说明，第 52–61 页主要为字母和图形素材，另有多组换色页。

### 来源、字体与交付边界

- 中文公开演示的 9 份 HTML 均与[来源目录](https://github.com/cclank/lanshu-html-ppt-templates/blob/main/catalog.json)公布的 SHA-256 一致。离线用 Chrome 以 1280 × 720 翻页，截图时隐藏悬浮放映工具按钮。Slides 采用官方全屏页。Pitch 采用官方播放器和本轮公开目录的本地响应缓存，画布约 660 × 371，保留导航箭头。两个仅抽样的 Pitch 方案在首屏采样时存在图片尚未加载的信号，未列入主选。
- **中文字体实测**。用 17 字测试串“季度复盘用户增长跨团队协作产品策略”在临时文本节点上测试嵌入的 Noto 中文字体，字重 700。通过 Chrome 的实际字形统计，9 套都出现 PingFang SC 回退。产品路线图有 1 字回退，千里江山 7 字，门店评审 9 字，纸上漫游 8 字。原因与来源说明的样本文字子集一致。建议成稿后按实际中文重新生成允许嵌入的同族子集，复查换行与竖排。单句测试不能推算总体缺字率。
- **素材来源**。[岚叔的来源说明](https://github.com/cclank/lanshu-html-ppt-templates/blob/main/NOTICE.md)明确区分了工具代码和模板。01–20 的原始包没有给出上游作者和许可，21–30 为该项目新制，模板授权仍未单列。推荐的是设计与交互方向，未取得第三方整套公开再分发许可。实际入库时单独核查模板、字体、图片和数据的适用条件，必要时独立实现并替换素材。没有购买、对外联系或发布。
- 本地比较页已在 Chrome 断网模式检查 388 张来源页截图、21 套详情、7 张交互状态截图、页序、放大和对照跳转。另检查 350–1440 像素的七种视口宽度，未做真实手机或其他浏览器验收。逐页索引、截图和探测记录都在 `previews/research-2026-12-14/`。
