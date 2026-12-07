# 本地来源与版本核对（仅作品归属与角色核对，2026-12-04）

**素材纪律。** 最终图片的入口限定 Wix 编辑页面、Cargo 编辑页面、Canvas 下载。下面的本地 Figma、Sketch、文档、源码及归档均作身份、工作范围、尺寸、版本与同名排错。没有从任何成品站下载图、没有选图或写案例。旧图板与交付件同字节只证明二者是同一文件；以后仍要记录编辑器或 Canvas 的实际取得路径。

## 两个错误挂图及可复核的旧版本

项目根 `/Users/bochengmeng/Documents/bocheng.meng`，子仓库 `bocheng.meng`。Git 提交 `eb738d3`（2026-11-26）说明为 “Use temporary visuals for two interface projects and simplify galleries”。此版网页配置用 Snap Implants 人像与装置参考图 12 项替换 uxtester，用 Poclain 素材 5 项替换 Bull User Echo；它们原本的职责和 Figma 链接仍在。父版 `dab2827` 的实际配置是 uxtester 15 图、Bull 10 图。两案均是十项内的独立项目，Snap/Poclain 是临时展示参考，无法作为这两案交付。

- `/Users/bochengmeng/Documents/bocheng.meng/bocheng.meng-source.zip`（222,210,907 字节）内含正确的早期十项配置和媒体；`/Users/bochengmeng/Documents/bocheng.meng/bocheng.meng-source-eb738d3.zip`（240,215,942 字节）是换过参考图的版本。前一压缩包的 15/15 uxtester、10/10 Bull、6/6 Novoprotein Web 和 20/20 Novoprotein Identity 图板，用 SHA-256 与下述 2026 年十月 `设计交付_修订` 逐件比对全部字节一致。各图实测尺寸和逐件指纹对应关系见内部清单 `/tmp/bcm-asset-dimensions.txt`。
- Cargo 原站的本地线索是 `Portfolio_2026_Node_Mapping.md`（每项均含对外 Cargo permalink），旧响应头记录中主机是 `bmeng.cargo.site`。以上是站点识别依据。压缩包是另建的展示网站代码和本地化媒体，不等同 Cargo 或 Wix 编辑器导出。
- 旧记录所指 `/Users/bochengmeng/Documents/Portfolio_2026` 这次在文件系统实查不存在。另有 `/Users/bochengmeng/Documents/bocheng.meng-versions`，所存为 11 月节点网站迭代 ZIP；Downloads 的 `Untitled.zip` 为 9 张 2560×1373 节点交互画面（19–27），均不证明早年 Wix 项目身份。

## 十项的本地对照尺寸（像素）

下表据未换图的 `bocheng.meng-source.zip` 逐件读取规格。这里的“对照”指早期网站图板，并不表示每张图是设计师最初的工程文件。除第 1–4 项外，未在下述 Li interview 的四个交付与补充源目录命中同字节文件。

| 十项名称 | 本地对照内容 | 与上游文件关系 |
|---|---|---|
| Novoprotein, Web | 6 张。首页设备合图 3000×1740，桌面全页 2040×9542，手机全页 750×12013，其余为宽 3000 的系统图板 | 与 `Li interview/设计交付_修订/01_Novoprotein_Web` 6/6 相同；原生 Web Figma 见下 |
| Novoprotein, Visual Identity | 20 张，多数 2400×1350，调色板 2400×1275，三张插画 8000×4500，演示模板总览 6000×3480 | 与 `04_Novoprotein_Branding` 20/20 相同；另有项目规范与演示模板 PDF |
| uxtester, uxoffice® | 15 张，设计画布 6800×5426，报告原稿 6200×4044，账号邮件 3340×2080，12 张任务／组件板宽 3000 | 与 `02_uxtester` 15/15 相同；旧包的首图是交付件编号 07，并非文件夹排序首张 |
| Bull User Echo | 10 张，原稿画布 6000×4276，逐层数据分析 3200×2035，其余宽 3000 | 与 `03_Bull_User_Echo` 10/10 相同；旧包首图是交付件编号 08 |
| The Red Pack | 3440×1440、15 秒 MP4；4 张 4380×2160 PNG | ZIP 内 `bocheng.meng/media/cases/the-red-pack/` |
| Urban Interactions, UABB | 1920×1080、15 秒 MP4；12 张 PNG，含 3215×2080、3215×1619、3295×1659 和 5100×3300 | `media/cases/urban-interactions/` |
| Optech Museum | 20 张；3600×2401 首张，主体图板 3672×2376，第 18 张 2688×1792 | `media/cases/optech-museum/` |
| The Moon Zine | 首张 2500×1664，其后 13 张铺展原尺寸均为 16667×11092 | `media/cases/the-moon-zine/` |
| LDTX | 6 张；2412×1542、2412×1560、3215×2080 三种尺寸 | `media/cases/ldtx/` |
| John Cage 4′33″ | 8 张；3600×2405、2048×1368、2500×1670，第 8 张纸本照片 3024×4032 | `media/cases/john-cage/` |

## 工作文件与来源层级

文件根为 `/Users/bochengmeng/Documents/Li interview`。以下五份 Figma 本地档案逐份打开 ZIP 容器，核对 `canvas.fig`、`meta.json`、内部文件名、导出时间等；没有把导出时间当作原始设计年份或进入远端编辑器的证据。

| 文件，位于 Figma工作文件/ | 字节 | 用于核实 |
|---|---:|---|
| uxtester — 界面设计.fig | 79,403,120 | uxtester 主工程。既有源节点审计包含可用性测试、专家评估、风格、基础 UI 组件四页；旧网站存 Figma 文件键 LEbHyhFwKLO2Hxs9Pcu4Xb |
| Bull User Echo — 界面设计.fig | 52,119,991 | 公牛委托的体验数据分析产品，含产品看板、评价、预警及权限；旧网站存独立键 M7wv53a24IO0lqzDZGY5rI |
| uxoffice® — 组件库.fig | 13,018,557 | 与 uxtester 同工具集的共享组件，不应冒称 Bull 独有设计 |
| uxoffice® — 邮件组件.fig | 601,678 | 同工具集账号邮件 |
| Novoprotein — Web Design.fig | 3,647,336 | Web 首页、组件，须同团队品牌规范分别归属 |

- `tmp/uxtester-native-inspect.zip`（约 1.7 MiB）是节点检查归档，解包目录同名。8 张节点 PNG 尺寸在 1100×688 至 1400×875（另含 1100×1295 高图）；1 份约 1.1 MiB 的节点 JSON。解包记录的页面顶层 nodes 数依次 181、17、6、117。它不是完整可编辑工程，与 79.4 MB Figma 区分。
- `isar 飞书/飞书20240404-000240/ux tester.sketch`（4,175,922 B）含交互方式、关键页面、3.0、控件等，其中两种关键页面方案为 10839×6782、9967×6782。邻近的 `ux tester交互方案.sketch`（2,794,331 B）有两套分页方案，主要画板 842×595。可以确认确实留有可编辑交互方案。网站项目说明把基底 UX 原型归于 UX 团队，把第二版界面、视觉层级与共享组件、开发协作归于 Bocheng。两个 Sketch 文件存在本身不足以把全部交互原型署给他。
- 同目录 `web_观察交互.pdf` 为 1 张 12420×8029 pt 说明板，文字层可辨密码、加载、最大化、下载、附件预览等状态。`UX office视觉风格一.pdf` / `UX-office视觉风格二.pdf` 各 3 页、1440×1080 pt。`ux_tester_web端产品文档.docx`、`uxtester 202009262100版本问题.docx`、`ux tester排期.xlsx`、`ux tester.xmind` 亦在。另有其他姓名署名的交互方案和设计总结。保存文件夹日期不能替代设计年份。
- `用户行为地图工具竞品分析 1013.pptx` 实读幻灯片 XML，94 页，题名是“用户行为地图工具竞品分析”。路径与题名可以确认团队材料存在，不能将研究题目或全部页归为 uxtester / Bull 的个人研究。
- `补充源文件/Novoprotein_Visual_Identity_Guidelines.pdf`（36 页、1920×1080 pt，封面 2026.5 / v1.0），`补充源文件/Novoprotein_Presentation_Template_2026.pdf`（31 页、1920×1080 pt），`修订文件` 另有 36 页字体系版本、1 页标志改良和 1 页色板。项目原稿的团队身份应以团队署名为准。
- `设计交付_修订/中英文配文.txt` 明确将 ISAR 旗下产品 uxtester 的第二版 UI 与 Bull 的整体界面及数据可视化分开，描述项目内样例数据由设计文件保留。对照用于界定职责，不作为上线、增长或有效性证明。另有 `设计交付_修订/Cargo_uxtester总览首图与链接.png` / `Cargo_Bull总览首图与链接.png` 等旧截图，仅是历史旁证。

## 现阶段未确定

- **Project Cubes。** 与两代本地源码 ZIP 内逐个读取的十项、旧十项表和可读页面配置均无同名项。没有在授权核查的本地项目／下载／原件目录找到能将 Cubes 对应至 Optech、UABB、The Red Pack 等任何一项的作品材料。Wwise 课程的游戏 Cube 是另一个已具课程身份的项目。应等待 Wix 编辑器或 Canvas 原始题名和实物交叉证据，再决定 Cubes 是独立旧案还是曾用标题。
- **最早 Wix。** 对候选目录内文本、链接与本地简历交叉核查；本人简历中有域名 `bmeng.me`（原简历 PDF 超链接同域名）和技能词 Editor X，未核实该域名在最早时由 Wix 托管。公开 Cargo 主机和较晚网址不提供 Wix 第一个站点名、站点 ID 或发布时间。本地 `Li interview/参考/portfolio-2022.pdf` 的首页署名为 Chengcheng Hou 的作品集。此处不把 `bmeng.me` 当 Wix 旧站的已证实地址，也不以外部参考作品代替。
