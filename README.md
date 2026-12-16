# 云野列车 Ⅸ · 城际

[开始随机旅程](https://fddzwm010.github.io/CloudRail/) · [直接进大站](https://fddzwm010.github.io/CloudRail/?start=hsr&style=0&view=yard) · [午夜高架货列](https://fddzwm010.github.io/CloudRail/?start=night&style=0)

上帝视角可以自由转动、拉近和俯瞰站场。切到驾驶室，看前方的道岔、信号和限速，听列车驶入隔音罩、跨过桥梁和停站时的声音。游戏默认自动驾驶，自动行车时仍然能选路。

## 从哪一站出发

| 主题线路 | 推荐玩法 |
| --- | --- |
| [高普同站](https://fddzwm010.github.io/CloudRail/?start=hsr) | 从远处驶向共用站房的高铁场和普速场。选进站股道后，出站选直通线正线，体验高速通过下一站。 |
| [高普邻站](https://fddzwm010.github.io/CloudRail/?start=pair&style=1) | 看两座并列的站房、换乘连廊和各自展开的到发线。 |
| [高铁专站](https://fddzwm010.github.io/CloudRail/?start=express&style=4) | 开八辆编组的长风号，离站后改走普速支线，注意数字仪表上的限速预告。 |
| [夜行货列](https://fddzwm010.github.io/CloudRail/?start=night&style=0) | 驾驶运煤列车上高架，从侧面观察屏障外的临街商铺、住宅与公路。 |
| [穿城铁路](https://fddzwm010.github.io/CloudRail/?start=metro) | 从高架下到地下枢纽，出站沿都会正线进入市中心和港区。 |
| [乡间慢车](https://fddzwm010.github.io/CloudRail/?start=rural) | 尝试在小站换到侧线，从另一组交叉渡线驶出。 |
| [雪岭长坡](https://fddzwm010.github.io/CloudRail/?start=pass) | 在海拔约 1,800 米的高原起步，沿长坡下行。打开暂停菜单查看海拔和前方变化方向。 |
| [云峡飞桥](https://fddzwm010.github.io/CloudRail/?start=gorge) | 俯看峡江货船和两岸绝壁，再切到驾驶室，沿主拱桥驶进对岸山洞。 |

暂停后打开「主题线路」，选择行程和初始城市风格。七种风格的灵感来自上海、重庆、纽约、洛杉矶、北京、休斯顿和波士顿。沿途聚落分为村落、乡野、镇区、小城、大城、都会。住宅、商铺和道路按每段股道的实际位置布置，在枢纽、道口和桥梁附近留出行车空间。

## 驾驶和选路

- **长风号**有三种涂装。游戏内专线最高限速 250 km/h，共线 130 km/h，进入普速线后降至 110 km/h。进站、道岔和局部线路有更低的限速。实际速度还会受到站距、坡度和制动距离的影响。
- **大型枢纽**可先选进站股道，再选三个出站方向。每个方向有正线和支线，暂停后也可以通过「线路预选」提前选好目的地。只有大城和都会的中大型地面枢纽才可能出现高普并场。最大场景有 50 个站台面、50 条到发线，岛式站台两侧各算一个站台面。玩家操作主场进路，最大站可选 1、3、5 道。附加车场的动车按各自的时刻进出站。
- **小站**有简易乘降、错列站台、尽头货线、岛式待避、分段汇入、交叉渡线、客货分场七种布局。部分二、三级站可以选择进出站线路。高铁按运行安排在部分小站沿正线通过。
- **视距**可在暂停菜单切换 1.6、2.4 和 3.4 公里三档。雨雾会降低能见度。手机默认 2.4 公里，在密集站场上也可以手动降低视距。

## 操作


| 功能 | 手机 | 键盘 |
| --- | --- | --- |
| 进站选道、出站选线 | 点进路图上的按钮 | 4、5、6，按按钮从左至右排列 |
| 切换自动和手动 | 点驾驶模式 | A |
| 加挡、减挡、惰行 | 牵引、制动、惰行 | W、S、N |
| 常用制动、紧急制动 | B7、紧停 | B、X |
| 鸣笛、环境声 | 右下鸣笛、右上扬声器 | 空格、M |
| 上帝视角、驾驶室 | 顶部视角图标 | 1、2 或 C |
| 观察 | 单指拖动、双指缩放、双击复位 | 拖动、滚轮缩放、Home 复位 |
| 车站、编组、昼夜和广播设置 | 暂停 | Esc |

iPhone 建议用 Safari 横屏打开。可以从分享菜单添加到主屏幕。首次使用需点右上角扬声器开启声音。报站与近处对话调用系统中文语音，语音不可用时仍有广播字幕和合成环境音。触屏版自动保存在本机浏览器中，换网址或清除网站数据不会同步进度。普通入口可接续之前版本的兼容存档。直接链接按行程、城市风格和进站起点分别保存。使用菜单开始新旅程时会替换当前入口的存档。

## 运行与设计参考

网页使用 WebGL 2、Web Audio 和系统语音合成。将 index.html、清单和图标放在同一静态站点即可运行。车站名称、建筑、编组及线路由程序生成，站距、站场容量、许可速度与动力学均按游戏体验设计。

- [重庆东站的三个横列式车场](https://www.cq.gov.cn/zwgk/zfxxgkzl/fdzdgknr/zdxm/dtxx/202402/t20240229_12977912.html)和[北京丰台站的高普分层枢纽](https://zdzqgw.beijing.gov.cn/zqfw/ftzdq/ftzzqjs/202206/t20220620_2747119.html)
- [JR 东日本 E6 系跨线运行资料](https://www.jreast.co.jp/e/press/20100201/pdf/attachment1and2.pdf)与[日本八云町铁路隔音设施资料](https://www.town.yakumo.lg.jp/uploaded/attachment/12359.pdf)
- [福田站动车实拍](https://commons.wikimedia.org/wiki/File:20240625_CR400AF-2079@G5618.webm)和[东京通勤列车实拍](https://commons.wikimedia.org/wiki/File:Train_at_a_train_station_in_Tokyo,_Japan.webm)

早期版本还参考了 [Amtrak 的站场和铁路术语图解](https://media.amtrak.com/wp-content/uploads/2017/07/NEC-Terms-primer-v1.pdf)、[Network Rail 的伦敦桥站外立交工程](https://www.networkrailmediacentre.co.uk/news/video-new-junction-to-unlock-london-bridge-railway-bottleneck-moves-closer-to-completion-as-first-tracks-are-laid)和[香港西九龙站的分层布局](https://www.highspeed.mtr.com.hk/en/about/wek.html)。这些链接仅供查阅。游戏不加载外部影像或录音。
