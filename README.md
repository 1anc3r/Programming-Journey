# Programming-Journey
那些年我写过的应用(大致按照时间由近及远排序)

---

# 会议纪要工具(Meeting-Minutes-Generator)

## 应用简介:
一个单文件、纯前端的会议纪要工具：填完会议主题、时间、地点、参会人员与会议内容，一键导出 TXT / MD / DOCX。不需要后端、不需要安装，双击 index.html 就能用；所有填写内容只在当前浏览器里处理，唯一可选的联网功能是自带 DeepSeek API Key 的「AI 智能填表」。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Meeting-Minutes-Generator)
* 在线使用: [https://1anc3r.github.io/Project-Cost-Estimator/](https://1anc3r.github.io/Meeting-Minutes-Generator/)

## 功能:
1. 会议基本信息、会议主要内容、后续工作安排三段式表单，条目可新增、删除、排序与撤销
2. 一键导出 TXT / MD / 公文格式 DOCX（A4、方正字体、页码），文件名按「会议日期_会议主题_会议纪要」生成
3. AI 智能填表：粘贴会议速记，调用 DeepSeek 整理成结构化字段，预览勾选后回填表单

## 技术要点
原生 HTML / CSS / JavaScript 构建成单文件应用，CSS、业务逻辑与 docx 9.16.1 全部内联；浏览器端生成 DOCX，localStorage 自动保存草稿；配套 57 项核心逻辑测试与 130 项基于 CDP 的端到端测试。

## 应用界面:
<img src="https://github.com/1anc3r/Meeting-Minutes-Generator/blob/main/test/screenshot-desktop.png?raw=true" width = "600" alt="" /><img src="https://github.com/1anc3r/Meeting-Minutes-Generator/blob/main/test/screenshot-ai.png?raw=true" width = "600" alt="" />

---

# 全国 MPA 优秀学位论文库(Awesome-MPA-Theses)

## 简介:
按第 1–10 届分目录收录全国公共管理硕士（MPA）优秀学位论文的原版 PDF，供 MPA 学员与研究者查阅。这不是应用，而是一个资料库。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Awesome-MPA-Theses)

## 内容说明:
1. 10 个届别目录，文件名带届号与序号，单篇为完整论文 PDF
2. 每届收录若干篇获奖论文，涵盖公共管理各研究方向
3. 根目录另附一篇《历届全国 MPA 优秀硕士学位论文特征分析及启示》

---

# 信息化项目费用测算工具(Project-Cost-Estimator)

## 应用简介:
面向信息化项目造价与预算人员，按照成都市（DB5101/T 5—2018、DB5101/T 6—2018）和四川省（TSCSIA 0015-2023）三个地方标准，用功能点法测算软件开发、运维与建设费用，并生成测算报表。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Project-Cost-Estimator)
* 在线使用: [https://1anc3r.github.io/Project-Cost-Estimator/](https://1anc3r.github.io/Project-Cost-Estimator/)

## 功能:
1. 一个站点覆盖成都 T5、成都 T6 与四川 TSCSIA 三套标准
2. 按 ILF / EIF 功能点计数，支持复用度与各类调整因子
3. 测算结果可导出 CSV 与 PDF 报告

## 技术要点
Vue 3 + TypeScript + Vite + Element Plus，Hash 路由，html2canvas + jsPDF 导出报表；纯静态、无后端，直接部署在 GitHub Pages。

---

# 家庭资产管理记账系统(Family-Asset-Management-System)

## 应用简介:
面向个人 / 家庭的轻量级记账与资产管理工具，支持日常记账、资产统计、收支分析、资产负债管理、预算管理与多币种，无需复杂配置，开箱即用。项目前后端分离，需要自建 Node.js + MySQL 服务。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Family-Asset-Management-System)

## 功能:
1. 收入 / 支出 / 转账三类记账，账户余额与资产负债统计
2. 支持六种币种，汇率每 6 小时自动更新
3. 预算超支预警，支持 CSV 导出与 JSON 备份恢复

## 技术要点
前端 Vue 3 + Vite + Element Plus + Pinia + ECharts，后端 Node.js + Express + MySQL 8 + JWT，7 张数据表；根目录提供 start.bat / start.sh 一键启动脚本。

---

# 企业项目管理系统(Project-Management-System)

## 应用简介:
一套面向企业项目管理场景的 Web 应用，覆盖项目从意向到完结的全生命周期管理，包括合作方管理、款项跟踪、附件归档、知识库与数据可视化分析。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Project-Management-System)

## 功能:
1. 项目全生命周期管理，合作方、合同与款项计划 / 回款跟踪
2. 字典驱动的阶段、款项、城市等下拉配置
3. 仪表盘图表与四川省 21 市州项目地图
4. 内置费用测算、税率计算、单位换算、会议纪要生成等小工具

## 技术要点
前端 Vue 3 + Vite + Element Plus + Pinia + ECharts + Leaflet；后端 Node.js + Express + MySQL 8（ngram 全文索引）；三角色权限与全量操作日志审计。

---

# Python 打包工具(PythonPackager)

## 简介:
给不熟悉命令行的 Python 用户准备的 Tkinter 小工具：选择入口脚本、图标和输出目录，勾选「打包成单个文件 / 不显示控制台」后调用 PyInstaller 生成 exe，并实时输出彩色日志。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/PythonPackager)

## 功能:
1. 自动探测本机 Python 解释器及版本
2. 单文件、无控制台、自定义图标等打包选项
3. 配置可存为 JSON 复用，日志按 INFO / WARNING / ERROR 分级着色

---

# 棋盘(Board)

## 简介:
Unity3D 小 Demo，用 Shader 生成围棋与象棋的棋盘网格。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Board)

## 技术要点
Shader 生成棋盘网格

## 运行效果:

<img src="https://github.com/1anc3r/Board/blob/master/Screenshots/Go.png?raw=true" width = "180" height = "320" alt="" /><img src="https://github.com/1anc3r/Board/blob/master/Screenshots/Chess.png?raw=true" width = "180" height = "320" alt="" />

---

# 重力迷宫(Gravity-Maze)

## 应用简介:
3D 迷宫小游戏，倾斜手机靠重力感应滚动小球，穿过迷宫到达出口。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Gravity-Maze)
* 应用下载链接: [点我下载](https://github.com/1anc3r/Gravity-Maze/blob/master/Gravity-Maze.apk?raw=true)

## 技术要点
1. 重力感应（加速度计）控制小球滚动
2. 场景内预设迷宫关卡
3. 单脚本 GameController 控制游戏流程

## 运行效果:

<img src="https://github.com/1anc3r/Gravity-Maze/blob/master/Screenshots/动图1.gif?raw=true" width = "300" height = "220" alt="" />

---

# 国际象棋(Chess)

## 应用简介:
3D 国际象棋，点选棋子后按规则走子、吃子，可与对手完整对局。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Chess)
* 应用下载链接: [点我下载](https://github.com/1anc3r/Chess/blob/master/Chess.apk?raw=true)

## 技术要点
1. 射线检测选中棋子
2. 国际象棋走子 / 吃子规则
3. 按棋子类型组织 Prefab 资源

## 运行效果:

<img src="https://github.com/1anc3r/Chess/blob/master/Screenshots/动图1.gif?raw=true" width = "300" height = "220" alt="" />

---

# 跳一跳(Jump-Jump)

## 应用简介:
复刻微信「跳一跳」的 3D 休闲小游戏：按住蓄力、松开跳到下一块平台，相机跟随。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Jump-Jump)
* 应用下载链接: [点我下载](https://github.com/1anc3r/Jump-Jump/blob/master/Jump-Jump.apk?raw=true)

## 技术要点
1. 各种 Transform 变换实现跳跃
2. 平台 / 玩家预制体
3. 相机跟随（CameraController）

## 运行效果:

<img src="https://github.com/1anc3r/Jump-Jump/blob/master/Screenshots/动图1.gif?raw=true" width = "300" height = "470" alt="" />

---

# 太空大战(Space-Shooter)

## 应用简介:
竖版太空射击小游戏，敌机与子弹不断来袭，带计分、音效和特效的多场景游戏。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Space-Shooter)
* 应用下载链接: [点我下载](https://github.com/1anc3r/Space-Shooter/blob/master/Space-Shooter.apk?raw=true)

## 技术要点
1. 场景切换管理
2. 离屏相机渲染
3. 音效与特效

## 运行效果:

<img src="https://github.com/1anc3r/Space-Shooter/blob/master/Screenshots/动图1.gif?raw=true" width = "300" height = "470" alt="" />

---

# 打砖块(Brick-Breaker)

## 应用简介:
3D 打砖块：鼠标或触屏移动挡板反弹小球击碎方块，吃到「+」道具可以增加弹容量。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Brick-Breaker)
* 应用下载链接: [点我下载](https://github.com/1anc3r/Brick-Breaker/blob/master/Block-Breaker.apk?raw=true)

## 技术要点
1. 射线检测 + 层遮罩定位挡板
2. Rubber 物理材质实现碰撞反弹
3. 预制体加载与销毁

## 运行效果:

<img src="https://github.com/1anc3r/Brick-Breaker/blob/master/Screenshots/动图1.gif?raw=true" width = "300" height = "470" alt="" />

---

# SpineRuntimesDemo
<img src="https://github.com/1anc3r/Spine-Runtimes-Demo/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介

使用[Spine Runtimes](https://github.com/EsotericSoftware/spine-runtimes)中的spine-libgdx作为lib编写的几个小Demo。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Spine-Runtimes-Demo)

## 运行效果:

<img src="https://github.com/1anc3r/Spine-Runtimes-Demo/blob/master/Screenshots/20170803_144535.gif?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/Spine-Runtimes-Demo/blob/master/Screenshots/20170803_144258.gif?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/Spine-Runtimes-Demo/blob/master/Screenshots/20170803_144358.gif?raw=true" width = "288" height = "512" alt="" />
<img src="https://github.com/1anc3r/Spine-Runtimes-Demo/blob/master/Screenshots/20170804_091039.gif?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/Spine-Runtimes-Demo/blob/master/Screenshots/20170803_144435.gif?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/Spine-Runtimes-Demo/blob/master/Screenshots/20170804_091109.gif?raw=true" width = "288" height = "512" alt="" />

---

# AirFree远程协助(Android + Windows)
<img src="https://github.com/1anc3r/AirFree-Client/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
AirFree是一款通过Android手机轻松访问、控制电脑的远程协助应用，能够为用户提供 Android 和 Windows 之间远程资源共享和设备控制功能，你不仅可以远程管理电脑中的资源，实现无线双向传输，还可以让 Android 手机摇身一变成为无线遥控器远程控制电脑。 

## 相关链接:
* Android端代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/AirFree-Client)
* Windows端代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/AirFree-Server)
* AirFree远程协助(Android)下载链接:: [AirFree-Client.apk](http://fir.im/airfree)
* AirFree远程协助(Desktop)下载链接: [AirFree-Server.exe](http://pan.baidu.com/s/1skI7QFF)

## 使用方法:
1. 手机和电脑连接相同的Wi-Fi，或者手机/电脑开放热点给电脑/手机连接，然后打开Windows Server（WS）端程序和Android Client（AC）端
2. 点击AC端主界面左上角的连接按钮，WS端会将IP地址以文字和二维码的形式呈现，可以输入或者扫码连接
3. 然后就可以放心食用了。如果不连接的话，还是可以使用文件管理功能，浏览本机的图片、音乐、视频、文档、应用。对了，Download是放置WS端给AC端传输文件的目录，DCIM是放置截图的目录

## 应用界面:

<img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/主页_文件.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/主页_遥控.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/主页_设置.png?raw=true" width = "288" height = "369" alt="" />

<img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/文件_远程设备.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/文件_内部存储.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/文件_搜索.png?raw=true" width = "288" height = "369" alt="" />

<img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/文件_图片.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/文件_视频.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/文件_音乐.png?raw=true" width = "288" height = "369" alt="" />

<img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/遥控_键鼠.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/遥控_手势.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/遥控_远程桌面.png?raw=true" width = "288" height = "369" alt="" />

<img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/遥控_语音.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/遥控_聊天.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/AirFree-Client/blob/master/Screenshots/设置_语言.png?raw=true" width = "288" height = "369" alt="" />

## 技术要点
项目中文件管理功能通过 ContentProvider 获取/处理本机资源。远程控制功能以 Socket 作为传输手段，以 Json 作为传输格式，以 AsyncTask、IntentService 完成远程控制/ 传输操作。通过此项目熟悉了 Android 四大组件的工作过程，掌握了基于 Socket 的网络编程， 掌握了Android的多线程编程，培养了使用第三方SDK的能力。 

---

# 天气(RxWeather)
<img src="https://github.com/1anc3r/RxWeather/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
天气应用。 

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/RxWeather)
* 应用下载链接: [![](https://img.shields.io/badge/download-v1.1-blue.svg)](https://github.com/1anc3r/RxWeather/blob/master/app/app-release.apk?raw=true)

## 应用界面
<img src="https://github.com/1anc3r/RxWeather/blob/master/Screenshots/1.png?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/RxWeather/blob/master/Screenshots/2.png?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/RxWeather/blob/master/Screenshots/3.png?raw=true" width = "288" height = "512" alt="" />

---

# 口袋
<img src="https://github.com/1anc3r/Pocket/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
口袋是一个工具与资讯聚合类应用，在[七磅](https://github.com/1anc3r/SevenPounds)的基础上加入很多以往项目中的代码，算是对我的Android学习之旅的阶段性总结。口袋一方面可以作为工具发短信打电话、管理各类型文件、查询天气、简单计算、翻译单词、摩斯电码、二维码扫描与生成，另一方面可以作为获取资讯的方式，提供了文章、趣闻、段子、图书、音乐、电影、妹子图、漫画、视频、游戏、编程方面的资讯，提供夜间模式和主题换色。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Pocket)

## 应用界面:

<img src="https://github.com/1anc3r/Pocket/blob/master/Screenshots/1.png?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/Pocket/blob/master/Screenshots/2.png?raw=true" width = "288" height = "512" alt=""/><img src="https://github.com/1anc3r/Pocket/blob/master/Screenshots/3.png?raw=true" width = "288" height = "512" alt=""/>
<img src="https://github.com/1anc3r/Pocket/blob/master/Screenshots/4.png?raw=true" width = "288" height = "512" alt=""/><img src="https://github.com/1anc3r/Pocket/blob/master/Screenshots/5.png?raw=true" width = "288" height = "512" alt=""/><img src="https://github.com/1anc3r/Pocket/blob/master/Screenshots/6.png?raw=true" width = "288" height = "512" alt=""/>

## 技术要点

项目采用 MVP 架构，Okhttp 和 Volley 加载网络数据，JSoup 解析 Json 数据， Glide 加载图片资源，SQLite 读写本机数据；使用 RecyclerView 加载多种布局，支持下拉刷 新上拉加载；应用支持主题换色、夜间模式、亮度调节。通过此项目掌握了 MVP 设计思想， 掌握了多种数据处理方式，学习了各种Android的性能优化技巧。

---

# 滑稽脸漫画(ComicFace)
<img src="https://github.com/1anc3r/ComicFace-Java/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/><img src="https://github.com/1anc3r/ComicFace-Kotlin/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
滑稽脸漫画是一个看漫画应用，漫画和滑稽的英文单词都是Comic。使用Kotlin开发，数据来自有妖气漫画。

## 相关链接:
* Kotlin项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/ComicFace-Kotlin)
* Java项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/ComicFace-Java)
* 应用下载链接: [点我下载](https://raw.githubusercontent.com/1anc3r/ComicFace-Kotlin/blob/master/app/app-release.apk?raw=true)

## 功能介绍:
1. 推荐: 推荐好看的漫画
2. 排行: 漫画排行榜
3. 分类: 以漫画类型分类

## 应用界面:

<img src="https://github.com/1anc3r/ComicFace-Java/blob/master/Screenshots/推荐.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/ComicFace-Java/blob/master/Screenshots/排行.png?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/ComicFace-Java/blob/master/Screenshots/分类.png?raw=true" width = "288" height = "369" alt=""/>
<img src="https://github.com/1anc3r/ComicFace-Java/blob/master/Screenshots/分类详情.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/ComicFace-Java/blob/master/Screenshots/漫画章节.png?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/ComicFace-Java/blob/master/Screenshots/动图1.gif?raw=true" width = "288" height = "369" alt=""/>

---

# 七磅(SevenPounds)
<img src="https://github.com/1anc3r/SevenPounds/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
七磅（榜）—— 灵魂的重量。 汇（pa）聚（qu）网络优质信息于七张榜单，为灵魂增重。 

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/SevenPounds)
* 应用下载链接: [![](https://img.shields.io/badge/download-v1.1-blue.svg)](https://github.com/1anc3r/SevenPounds/blob/master/app/app-release.apk?raw=true)

## 应用界面:

<img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/动图1.gif?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/动图2.gif?raw=true" width = "288" height = "512" alt=""/>

<img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/侧边栏.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/见闻如是说.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/见闻如是说_详情.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/读书如抽丝_书评.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/读书如抽丝_书榜.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/读书如抽丝_详情.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/听音如沐风_乐评.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/听音如沐风_乐榜.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/览图如流水.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/观音如造梦_影评.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/观影如造梦_影榜.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/吐槽如瀑布.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/游戏如人生_分类.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/游戏如人生_周榜.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/编程如逆旅_详情.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/编程如逆旅_个人.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/编程如逆旅_项目.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/SevenPounds/blob/master/Screenshots/编程如逆旅_组织.jpeg?raw=true" width = "288" height = "369" alt=""/>

## 技术要点

项目采用 MVP 架构，Okhttp 和 Volley 加载网络数据，JSoup 解析 Json 数据；使用 RecyclerView 加载多种布局，支持下拉刷 新上拉加载；应用支持主题换色、夜间模式、亮度调节。通过此项目掌握了 MVP 设计思想， 掌握了多种数据处理方式，学习了各种Android的性能优化技巧。

---

# 无疾
<img src="https://github.com/1anc3r/NoDiseases/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
无疾 —— 即没有疾病。旨在提供疾病自查及医疗资讯的资讯类应用。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/NoDiseases)
* 应用下载链接: [![](https://img.shields.io/badge/download-v1.1-blue.svg)](https://github.com/1anc3r/NoDiseases/blob/master/app/app-release.apk?raw=true)

## 功能介绍:
1. 疾病自查: 
    可以按照身体部位和科室分类来查询疾病，也可以点击右上角搜索按钮按照疾病名称和症状查询疾病，点击结果可以浏览疾病简介、病因、预防、病状、药品、食品、检查等
2. 医学百科: 
    了解医学相关的资讯和知识，按照诸多标签进行分类，以新闻的形式呈现
3. 附近医院 : 
    以我的位置为中心，搜索方圆5公里内的医院，地图和定位由高德地图提供

## 应用界面:
<img src="https://github.com/1anc3r/NoDiseases/blob/master/Screenshots/医学百科.png?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/NoDiseases/blob/master/Screenshots/疾病自查.png?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/NoDiseases/blob/master/Screenshots/附近医院.png?raw=true" width = "288" height = "369" alt=""/> 

---

# 西邮记(XUPT)
<img src="https://github.com/1anc3r/XUPT/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
西邮记是一款教务信息查询应用（已上线），应用实现了课表、成绩查询，考勤记 录查询、统计及申诉，图书借阅查询、续借及收藏，英语四六级查询。 

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/XUPT)
* 应用下载链接: [![](https://img.shields.io/badge/download-v1.2-blue.svg)](http://fir.im/xupt)

## 应用界面:

<img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/动图1.gif?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/动图2.gif?raw=true" width = "288" height = "512" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/动图3.gif?raw=true" width = "288" height = "512" alt=""/>

<img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/课表.jpeg?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/成绩单.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/个人信息.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/成绩单_夜间.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/课表_夜间.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/课表_桌面.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/图书馆_检索.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/图书馆_详情.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/图书馆_我的.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/考勤表_明细.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/考勤表_申诉.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/考勤表_统计.jpeg?raw=true" width = "288" height = "369" alt=""/>

<img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/侧边栏.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/设置.jpeg?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/XUPT/blob/master/Screenshots/应用信息.jpeg?raw=true" width = "288" height = "369" alt=""/>

## 技术要点
项目采用 MVP 架构，通过 Fiddler 抓包并分析，模拟网络数据请求；使用自定义 View 实现课表布局；使用 RemoteView 实现课表桌面小组件。通过此项目熟悉了 MVP 设计 思想，学习了如何抓包，掌握了基于HTTP的网络编程，掌握了自定义View。 

---

# 成都医学院教务
<img src="https://github.com/1anc3r/CMC/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="AirFree"/>

## 应用简介:
成都医学院教务是一款教务信息查询应用。功能基本同[XUPT](https://github.com/1anc3r/XUPT)。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/CMC)
* 应用下载链接: [![](https://img.shields.io/badge/download-v1.2-blue.svg)](https://github.com/1anc3r/CMC/blob/master/app/app-release.apk?raw=true)

## 应用截图:
<img src="https://github.com/1anc3r/CMC/blob/master/Screenshots/课表.png?raw=true" width = "288" height = "512" alt="" /><img src="https://github.com/1anc3r/CMC/blob/master/Screenshots/成绩单.png?raw=true" width = "288" height = "512" alt=""/><img src="https://github.com/1anc3r/CMC/blob/master/Screenshots/桌面课表.png?raw=true" width = "288" height = "512" alt=""/>

---

# 蓝牙聊天室(Bluetooth-Chatroom-Demo)
<img src="https://github.com/1anc3r/Bluetooth-Chatroom-Demo/blob/master/app/src/main/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
蓝牙聊天室，课堂作业。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Bluetooth-Chatroom-Demo)
* 应用下载链接: [![](https://img.shields.io/badge/download-v1.1-blue.svg)](http://fir.im/bluetoothchatroom)

## 应用界面
<img src="https://github.com/1anc3r/Bluetooth-Chatroom-Demo/blob/master/Screenshots/大厅.png" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/Bluetooth-Chatroom-Demo/blob/master/Screenshots/连接.png" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/Bluetooth-Chatroom-Demo/blob/master/Screenshots/聊天室.png" width = "288" height = "369" alt="" />

---

# Cinema-Management-System-Android(影院管理系统Android版)
## 简介
大三下期 Java Android 课程设计——影院管理系统 Java Android 版.

* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Cinema-Management-System-Android)

## 技术
1. Java Android.
2. MySQL.
3. MVC.
4. MVP.

## 截图

<img src="https://github.com/1anc3r/Cinema-Management-System-Android/blob/master/Screenshots/影厅.png?raw=true" width = "288" height = "369" alt="" /><img src="https://github.com/1anc3r/Cinema-Management-System-Android/blob/master/Screenshots/影片.png?raw=true" width = "288" height = "369" alt=""/><img src="https://github.com/1anc3r/Cinema-Management-System-Android/blob/master/Screenshots/影片详情.png?raw=true" width = "288" height = "369" alt=""/>

---

# Cinema-Management-System-Web(影院管理系统Java Web版)

## 简介:
大三上期 JavaWeb 课程设计——影院管理系统 Java Web 版.

项目链接:http://www.1anc3r.cn/CinemaManagementSystem（已停止维护）

* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Cinema-Management-System-Web)

## 技术
1. JavaWeb.
2. MySQL.
3. MVC.

## 截图

<img src="https://github.com/1anc3r/Cinema-Management-System-Web/blob/master/Screenshots/影厅.png?raw=true" width = "959" height = "465" alt="1" />
<img src="https://github.com/1anc3r/Cinema-Management-System-Web/blob/master/Screenshots/座位.png?raw=true" width = "959" height = "465" alt="2" />

---

# Cinema-Management-System-Java(影院管理系统Java GUI版)
## 简介
大二下期 Java GUI 课程设计——影院管理系统 Java GUI 版.

* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Cinema-Management-System-Java)

## 技术
1. Java Swing.
2. MySQL.
3. MVC.

## 截图

<img src="https://github.com/1anc3r/Cinema-Management-System-Java/blob/master/Screenshots/1.png?raw=true" width = "1092" height = "500" alt="1" />
<img src="https://github.com/1anc3r/Cinema-Management-System-Java/blob/master/Screenshots/2.png?raw=true" width = "1092" height = "500" alt="2" />
<img src="https://github.com/1anc3r/Cinema-Management-System-Java/blob/master/Screenshots/3.png?raw=true" width = "1092" height = "500" alt="3" />
<img src="https://github.com/1anc3r/Cinema-Management-System-Java/blob/master/Screenshots/4.png?raw=true" width = "1092" height = "500" alt="4" />
<img src="https://github.com/1anc3r/Cinema-Management-System-Java/blob/master/Screenshots/5.png?raw=true" width = "1092" height = "500" alt="5" />
<img src="https://github.com/1anc3r/Cinema-Management-System-Java/blob/master/Screenshots/6.png?raw=true" width = "1092" height = "500" alt="6" />
<img src="https://github.com/1anc3r/Cinema-Management-System-Java/blob/master/Screenshots/7.png?raw=true" width = "1092" height = "500" alt="7" />

---

# Cinema-Management-System-C(影院管理系统C语言命令行版)
## 简介
大一下期C语言课程设计——影院管理系统 C 版.

* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Cinema-Management-System-C)

## 技术
1. 链表.

## 截图

<img src="https://github.com/1anc3r/Cinema-Management-System-C/blob/master/Screenshots/screenshot_0.gif?raw=true" width = "466" height = "599" alt="1" />

---

# 哈夫曼文件压缩/解压(File-Compression-Decompression)

## 简介:
大二课程设计：基于哈夫曼树的文件压缩与解压，提供 C、C++ 两种实现，另附 Python 版本对照。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/File-Compression-Decompression)

## 技术要点
1. 哈夫曼树编码与解码
2. C++ 位流读写封装（Bitstream）
3. 同一算法多语言对照实现

---

# 8 Queen(八皇后)
<img src="https://github.com/1anc3r/8-Queen/blob/master/queen.png?raw=true" width = "96" height = "96" alt="FileView"/>

## 简介
这是一个使用回溯算法实现八皇后问题的Java程序。我在大二学习数据结构，数据结构和算法非常有趣，所以结合Java GUI创建了一个八皇后程序。这个程序使用回溯算法。

## 功能
1. 回溯算法。
2. Java GUI 程序。
3. 你可以按左键和右键切换解决方案。

## 截图
<img src="https://github.com/1anc3r/8-Queen/blob/master/2017-04-23_15-33-15.gif" width = "329" height = "338" alt="FileView"/>

---

# Horse Riding Board(马踏棋盘)
<img src="https://github.com/1anc3r/Horse-Riding-Board/blob/master/horse.png?raw=true" width = "96" height = "96" alt="FileView"/>

## 简介
这是一个使用贪心算法实现骑马问题的 Java 程序。我是大二数据结构的学生，对数据结构和算法非常感兴趣，所以结合 Java GUI 创建了一个棋盘骑马程序。程序使用贪心算法，每次选择当前八个坐标中下一步可行路径最少的方向作为下一步，这是局部最优解。

## 功能
1. 贪心算法。
2. Java 图形用户界面程序。

## 截图
<img src="https://github.com/1anc3r/Horse-Riding-Board/blob/master/2017-04-23_15-41-49.gif" width = "329" height = "338" alt="FileView"/>

---

# 图片爬虫(Pic-Spider)

## 简介:
基于 Python 的图片爬虫，按正则前缀 / 后缀关键词抓取指定网页的图片，按序号命名保存；迭代了 4 个版本，并提供 PyInstaller 打包的 exe。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Pic-Spider)

## 功能
1. 正则前缀 + 后缀双关键词匹配图片
2. 多站点兼容，自动创建保存目录
3. 图片按序号命名，避免重名覆盖

---

# 多项式运算器(Polynomial-Function-Operator)

## 简介:
大二数据结构课程设计，用 C 语言实现的多项式四则运算控制台程序。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Polynomial-Function-Operator)

## 技术要点
1. 多项式四则运算
2. 按功能拆分 func / view 模块
3. 附带可直接运行的 exe

---

# 贪吃蛇(Snake)

## 应用简介:
早期的 Android 贪吃蛇小游戏，Eclipse 工程，支持手势与按键控制，含三种颜色的星星素材。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Snake)

---

# 计算器(Calcultor)
<img src="https://github.com/1anc3r/Calcultor/blob/master/ic_launcher-web.png?raw=true" width = "96" height = "96" alt="icon"/>

## 应用简介:
我的第一个 Android 应用，模仿 iPhone 计算器的界面，用栈实现表达式解析，支持复杂多项式计算。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Calcultor)

## 技术要点
1. 大学一年级首个 Android 作品，前后重写过三次
2. 用栈解析表达式，支持多项式运算
3. 单 Activity + Calculator 计算类

---

# 学生信息管理系统(Student-Management-System)

## 简介:
大一课程设计热身项目，基于 C 语言链表实现学生信息的增删改查，带登录、注册与文件持久化。

## 相关链接:
* 项目代码链接: [![](https://img.shields.io/badge/github-1anc3r-yellowgreen.svg)](https://github.com/1anc3r/Student-Management-System)

## 技术要点
1. 链表实现学生信息管理
2. 登录 / 注册 / 找回密码
3. 文本文件持久化（student.txt / usr.txt）
