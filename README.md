# 云野列车 CloudRail

**在随机世界中驾驶列车，享受自由探索的乐趣！**

[在线驾驶](https://fddzwm010.github.io/CloudRail/) · V28 连续路网 · 支持电脑与 iPhone 横屏

云野列车是一款 3D 像素风火车驾驶游戏。你可以开着普速客车沿河谷穿行，看旁边高架桥上的动车超过你，也可以牵引满载煤炭的货车，在雨雪中提前减速进站。

## 开始第一趟旅程

1. 选择高速动车、普速客车或货运列车，点「生成路网」。
2. 在地图上选择起点和终点，查看沿线地形与途经站，再点「确认并发车」。
3. 在上帝视角拖动观察周围的线路，或切到驾驶室，按限速控制牵引与制动。想沿途看风景，可以开启自动驾驶。
4. 行驶中打开地图，查看列车位置或重新规划终点。遇到分岔，在进路锁定前选择可用的方向。

## 线路与风景

- **双线与单线**。常见的双线各自承担一个方向。部分支线只铺一条轨道，列车需要在车站会让。
- **高普并行**。高速铁路与普通铁路各有自己的股道。两组线路在走廊里并行时，可以遇到同向超越和对向交会。
- **地貌与聚落**。从平原、河谷走向山地，沿途的农田、村镇和城市随地势变化。世界由程序随机生成，里程和地形经过游戏化压缩。

## 操作

用双指或滚轮对准想看的位置缩放，点「全域」查看完整路网。

### 查看沿线实景

规划地图默认半径为 120 km。路网会随列车前进调整范围，靠近边缘时保留相邻车站。旧存档的长途路线可按需要扩展地图。

- 选好起终点，在「沿途实景」点一个站名即可放大。列表会显示累计里程和通过站。点「查看全程」回到行程全貌。
- 远处的新地块需要短暂测绘。地形、轨道、站房、街区和村落来自行车场景的生成器。继续放大能看到站台编号。全域和局部均按屏幕分辨率绘制地形。新区域的山影、水岸和等高线会逐步补齐，绘制期间也能沿完整线路选站。
- 自动驾驶预览会按当前计划考虑侧线会让。途中改道、选台或切换驾驶模式后，实际进路可能变化。动态车流按行车时刻显示。

### 选择支线

- **沿线追踪**。地图上的支线从分岔处连续通往目的站。点区间可查看两端车站和里程。站内多余股道经渡线并回正线。市郊快线两端的方框表示换乘厅。

- **发车前**，选好起点和终点，在「沿途分岔」里点「选线」，地图会放大到岔口。也可以直接点支线或站名。查看两条线路各自经过的车站和汇合后的下一站，再选想走的那一条。标注「通过」的车站不停靠。
- **行驶中**，打开地图点「前方分岔」或行程表中的「选线」。道岔锁定前可以改选，终点不变。绿色是当前行程，紫色是另一条可选线路。
- **指定跨区线路**，点地图上的区间查看两端车站，点「经此线前往」预览新路线和增加的里程，确认后生效。避开需要原地折返或无法接回终点的路线。
- **识别独立邻线**，高铁与普铁并行时，邻线有自己的两端车站和来往列车。没有联络道岔的地方不能直接跨线。


| 功能 | 手机 | 键盘 |
| --- | --- | --- |
| 始发站提前关门 | 点左上角站名 | Enter |
| 岔路选线 | 点进路图上的按钮 | 4、5、6，按按钮从左至右排列 |
| 切换自动和手动 | 点驾驶模式 | A |
| 加挡、减挡、惰行 | 牵引、制动、惰行 | W、S、N |
| 常用制动、紧急制动 | B7、紧停 | B、X |
| 鸣笛、环境声 | 右下鸣笛、右上扬声器 | 空格、M |
| 上帝视角、驾驶室 | 顶部视角图标 | 1、2 或 C |
| 观察 | 单指拖动、双指缩放、双击复位 | 拖动、滚轮缩放、Home 复位 |
| 暂停与设置 | 暂停 | Esc |

在 iPhone 上建议用 Safari 横屏游玩。可从分享菜单添加到主屏幕。点扬声器图标开关声音，系统缺少中文语音时仍可看字幕。存档保存在当前浏览器中，不同网址之间不会自动同步。

## 运行与设计参考

网页使用 WebGL 2、Web Audio 和系统语音合成。将 index.html、清单和图标放在同一静态站点即可运行。车站名称、建筑、编组及线路由程序生成，站距、站场容量、许可速度与动力学均按游戏体验设计。

- [NOAA 夏威夷山脉的雨影](https://www.climate.gov/news-features/featured-images/rain-shadows-summits-hawaii)、[美国国家公园管理局的亚高山林带资料](https://www.nps.gov/olym/learn/nature/subalpine-forests.htm)和[全球人口与海拔分布研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC24316/)
- [新老成昆铁路与法拉展线](https://www.ccdi.gov.cn/xbln/202302/t20230206_244817.html)、[箱根登山电车](https://www.hakonenavi.jp/special/features/)和[瑞士阿尔布拉铁路](https://www.rhb.ch/en/excursions/railway-adventure-trail-albula/)
- [重庆东站的三个横列式车场](https://www.cq.gov.cn/zwgk/zfxxgkzl/fdzdgknr/zdxm/dtxx/202402/t20240229_12977912.html)和[北京丰台站的高普分层枢纽](https://zdzqgw.beijing.gov.cn/zqfw/ftzdq/ftzzqjs/202206/t20220620_2747119.html)
- [JR 东日本 E6 系跨线运行资料](https://www.jreast.co.jp/e/press/20100201/pdf/attachment1and2.pdf)与[日本八云町铁路隔音设施资料](https://www.town.yakumo.lg.jp/uploaded/attachment/12359.pdf)
- [福田站动车实拍](https://commons.wikimedia.org/wiki/File:20240625_CR400AF-2079@G5618.webm)和[东京通勤列车实拍](https://commons.wikimedia.org/wiki/File:Train_at_a_train_station_in_Tokyo,_Japan.webm)

早期版本还参考了 [Amtrak 的站场和铁路术语图解](https://media.amtrak.com/wp-content/uploads/2017/07/NEC-Terms-primer-v1.pdf)、[Network Rail 的伦敦桥站外立交工程](https://www.networkrailmediacentre.co.uk/news/video-new-junction-to-unlock-london-bridge-railway-bottleneck-moves-closer-to-completion-as-first-tracks-are-laid)和[香港西九龙站的分层布局](https://www.highspeed.mtr.com.hk/en/about/wek.html)。V27 的路基排水、站前街区和乡村院落还参考了[国家铁路局《铁路路基设计规范》发布说明](https://www.nra.gov.cn/xwzx/xwxx/xwlb/202204/t20220405_279951.shtml)、[无锡站片区更新案例](https://jsszfhcxjst.jiangsu.gov.cn/art/2026/11/5/art_8642_11854804.html)和[中山市村庄规划编制指引](https://www.zs.gov.cn/attachment/0/439/439038/2150003.pdf)。这些链接仅供查阅。游戏不加载外部影像或录音。
