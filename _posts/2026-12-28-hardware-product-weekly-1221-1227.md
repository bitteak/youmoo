---
layout: post
title: "硬件产品周报：2026.12.21–12.27"
date: 2026-12-28 09:45:00 +0800
description: "Friend 把 AI 吊坠套餐涨到 999 美元/月，创始人称每活跃用户推理成本 500–900 美元；同周 Rabbit 把 agent 搬回用户本机。荷兰法院判 Meta 智能眼镜停售、FCC 追溯封杀 9 家 DJI 白牌——推理成本与监管同时进入 BOM。"
tags: [hardware, 消费电子, 可穿戴, AI眼镜, 机器人]
---

## 本周主线

圣诞周，硬件新闻很少：没有融资、没有医疗硬件、没有新加坡和众筹条目。但三条线各自给出了同一个意思——**AI 硬件的成本、合规和分发，正在从「软件问题」变成「硬件规格问题」。**

第一条最直白。Friend 把陪伴吊坠的套餐从 249 美元/月拉到 999 美元/月，年付 11,988 美元；创始人给的理由不是品牌溢价，而是每活跃用户每月推理成本 500–900 美元。这几乎是成本披露：云端推理按人头计费的 AI 硬件，毛利在模型侧而不在 BOM 侧，能涨多少由推理账单决定。同周 Rabbit 给出反向解法——OS3 把 agent 装回用户自己的设备本地跑，R1 退化成远程语音入口（[The Verge](https://www.theverge.com/ai-artificial-intelligence/1062692/rabbit-r1-rebirth-os3-software-update)）。同一个成本项，一家把它写进价目表，一家把它转嫁给终端的算力和功耗。

第二条是监管走到了设计层。荷兰法院判 Meta 的智能眼镜立即停售，核心论点不是数据合规流程，而是「眼镜的隐蔽设计与录制指示灯不足以让他人判断」（[The Verge](https://www.theverge.com/tech/1062676/meta-glasses-ban-sales-court-netherlands)）；FCC 同一天回溯封杀 9 家「DJI 白牌」（[The Verge](https://www.theverge.com/gadgets/1062644/fcc-dji-white-label-ban)）。提示机制的有效性、零部件的上游归属，都开始直接决定一台设备能不能在欧美上市。

第三条在分发端。ifanr 转述 Google 大客户部的口径：AI 模式下提问长度是传统搜索的 3 倍，「记住我的」这类个性化搜索量增长 5 倍（[ifanr](https://www.ifanr.com/1703310)）。用户开始描述麻烦而不是说品类——能进 AI 答案的是结构化、可验证的产品数据，这就把冷落多年的规格书和认证第一次推到了转化链条的前端。

## 新品发布

### 三星 Boiling Alert 感应灶：不用探头也不用摄像头，听振动

感应灶判断水开，行业常规做法是贴温度探头或加摄像头。三星的做法是检测液体接近沸腾时的高频振动变化，识别到之后自动降功率（[The Verge](https://www.theverge.com/tech/1062091/samsung-induction-cooktop-ces-boiling-alert-sensor-vibration)）。官方限定只支持装水的锅，其他食物「不支持」——这是典型的用单一信号把问题收窄到可解范围。CES 2027 开幕前两周预告，价格未公布。

### ruka studio TD-1：机身是一根铝条，唱片竖直转

洛杉矶团队（成员来自前 Apple 工程师与设计师）做的立式唱机。机身是仅 3 英寸宽的整块机加工铝条，唱片竖直转动、唱臂横跨盘面，可挂墙或用落地架、桌面架；支持蓝牙、Wi-Fi 和 RCA 模拟输出，不需要 App 或触屏（[designboom](https://www.designboom.com/technology/vertical-aluminum-turntable-ruka-studio-records-td-1/)）。已开始预售，1,799 美元，首批 2027 年 11 月出货。前 Apple 出身的产品，答案往往是「把电子件藏进一块铝里」——代价是十一个月的交付周期。

### Ozlo Sleepbuds 2：跑完八小时还剩两成电

Engadget 给 8.5/10，称它「可能是夜里佩戴最舒服的耳机」（[Engadget](https://www.engadget.com/2353180/ozlo-sleepbuds-2-review/)）。标称 14 小时续航，实测八小时睡眠后剩 20–30%；充电盒兼作睡眠监测，附多种尺寸耳塞；279 美元（促销 249 美元）。短板明确：不适合日常听歌，唤醒与连接偏慢，睡眠数据不会自动上传。

### Tesla Cybercab 首次交付私人买家

29,995 美元，另需 299 美元/月订阅自动驾驶服务；两座、无方向盘无踏板；车子自行从工厂开到奥斯汀一位房产中介家门口（[The Verge](https://www.theverge.com/transportation/1062349/tesla-first-autonomous-cybercab-private-delivery-austin-mkbhd-bet)）。条款比产品更值得看：不能在该服务区外运营、不可商用、不可转售；提车后买家只能用屏幕摇杆以 2 mph 挪进车道。29,995 的售价是入口，299 美元/月的订阅和一堆用途限制才是实际的商业模型。

### Amos Sweets 骨传导棒棒糖：电池和糖体被设计成同时耗尽

深圳公司做的一次性音乐棒棒糖（[Hackaday](https://hackaday.com/2026/12/21/the-disposable-bluetooth-lollipop/)）。17cm 的棒子里塞一颗 15mm 骨传导振子，糖体只是振子和牙齿之间的机械耦合件，配泡沫耳塞（塞住耳朵反而更响）；电路全在头像端——20mm 圆形 PCB 加 90mAh 601515 软包电芯，无充电口，标称 30 分钟播放。主控是 Bluetrum AB5617（32 位 RISC-V 蓝牙音频 SoC，BT 5.3），同一块板上还留着 MIC+/MIC- 空焊盘：预载播放器、录音机、蓝牙接收器三款产品共用这块板。这是本周最省的 BOM 设计教学——**用一套板子覆盖三个成品，把无充电口这种「缺陷」设计成寿命匹配**。

## 机器人与自动化

### 自变量 XCOCOBOT「椰仔」：为窄门和门槛设计的通用服务机器人

12/22 发布，轮式双臂，面向酒店、康养、文旅与服务式公寓（[ifanr](https://www.ifanr.com/1703310)）。底盘 490×550×323mm、占地不足 0.3㎡，可过 60cm 窄门、跨 4cm 门槛；四舵轮四驱支持全向移动与原地转向；单手最高触达 1.8m，单臂负载 3kg、双臂协同 6kg。标配 G 型夹爪，可选自研 TwinDEX 3F 三指手（单手 9 个自由度、8 个主动、带关节位置反馈与触觉）。整机噪声低于 50dB、磷酸铁锂续航超 4 小时、断电可锁止机械臂与腰部关节。

软件原生搭载 WALL-B 统一模型和 XR-Harness 智能体框架；另售同构外骨骼 TwinDEX 3FUMI 用于无本体采数据，官方称比真机遥操作效率高约 5.3 倍。价格未公布。真正值得记的是「60cm 窄门 + 4cm 门槛」这两个数：服务机器人的实际部署瓶颈从来不是抓取精度，而是酒店的走廊和地毯。

## 玩具与教育

### Yoto Mini 第四代：实体卡片只是 NFC 钥匙

109.99 美元，今年 9 月底上市。本质是带蓝牙和 Wi-Fi 的音箱，「实体卡片」只是 NFC 钥匙，内容走 App 或本地存储（[The Verge](https://www.theverge.com/tech/1059074/yoto-mini-4th-gen-kids-music-player-hands-on)）。The Verge 编辑家快三岁的孩子日常在用，最爱的是插卡拔卡这个动作本身——付费买的是机械交互，不是音频内容。

### Cyber-Duck：用 Arduino Uno Q 复刻 Microduck 四足

Make 的项目教程，8–16 小时、中等难度（[Make](https://makezine.com/projects/cyber-duck-build-the-xgo-duck-robot-a-diy-microduck/)）。起因是 2025 年 Maker Faire Rome 上 Arduino 用 Uno Q 演示了 XGO 的四足平台，2026 年 7 月 Arduino 团队飞了一趟深圳办公室。

## 创新项目

- **最小的 3D 打印机械七段显示**（sjm4306）：橙色耗材做笔画、黑面板开孔，两个凸轮轴加一对齿轮、一颗步进电机驱动，磁铁和霍尔传感器找零点。原设计让滑块走打印导轨、摩擦太大，后改成自由摆动的臂（[Hackaday](https://hackaday.com/2026/12/21/building-the-smallest-3d-printed-seven-segment-display/)）。
- **NoRA**（KD2NFC）：把 MeshCore 中继跑在 LibreSDR（Zynq + AD9361）上——Zynq 的 FPGA 逻辑完全没用上，MeshCore repeater 直接跑 ARM 核；顺手把 Tezuka 固件的 GSM 频偏校准换成 LTE（美国 GSM 已退网）。代码在 GitHub（[Hackaday](https://hackaday.com/2026/12/21/lora-module-how-about-nora-meshcore-on-the-libresdr/)）。
- **Egg Boy Color**（Chris）：约一张 GBA 卡带大小，CNC 铝壳阳极紫，1.54 英寸 320×320 方屏，200mAh 电芯够玩几小时。它本质上不是模拟器：CPU 与 RAM 拆自 Game Boy Color 主板，RP2040 只负责把 GBC 视频信号转成 SPI——用一颗 3 美元的 MCU 替代一整套视频合成电路（[Hackaday](https://hackaday.com/2026/12/25/egg-boy-color-was-designed-to-crack-a-smile-no-matter-the-size/)）。
- **AI 鸟食器**（Georg）：3D 打印壳 + 树莓派 4 + IMX477（IR-cut），Frigate 先判「这是鸟」，经 MQTT 交给用 iNaturalist 数据训练的 YAMY 认种，另一路 BirdNET-Go 用叫声识别。自 2026 年春天已认出 155 个物种、录到 4500 次灰林鸮鸣叫，还撞上一只埃及雁；鸟群扎堆时一次把内存打爆（[Hackaday](https://hackaday.com/2026/12/23/crashing-the-bird-feeder-party/)）。
- **MASS**（Music Assistant Selector，MrEcosse）：把 Music Assistant 的专辑渲染成「架子上的一排 CD」、播放列表渲染成 mixtape、网络电台变成老收音机面板，触屏点选即播。Pi 5 + 宽屏触控，JS + Python，GitHub 开源（[Hackaday](https://hackaday.com/2026/12/25/mass-ively-skeumorphic-interface-makes-digital-music-fun-again/)）。

## 行业动态与监管

### FCC 追溯封杀 9 家「DJI 白牌」

12/22 公告点名 Anzu、Cogito、Fikaxo、Lyno Dynamics、Skyhigh Tech、Spatial Hover、SZ Knowact、WaveGo、Xtra：60 天内停止进口、营销与销售，已售出设备用户可继续使用；禁令同时波及广州极飞（Xaircraft）的无人机零部件（[The Verge](https://www.theverge.com/gadgets/1062644/fcc-dji-white-label-ban)）。FCC 甚至在 Xtra 和 DJI 的申报材料里找到了同一个员工名字。追责依据是申报材料的可追溯性，而不是拆机鉴定。

### 荷兰法院判 Meta 立即停售智能眼镜

认定其未落实保护他人隐私的保障、处理摄像头画面时违反 GDPR：Meta 须在 1 月 18 日前停止处理荷兰居民的录像并用于训练模型；逾期后每天罚 10 万欧元、上限 1,000 万欧元（[The Verge](https://www.theverge.com/tech/1062676/meta-glasses-ban-sales-court-netherlands)）。罚则只针对 Meta，不涉及代工方 Luxottica；判决特别质疑录制指示灯的有效性，并指出眼镜的隐蔽设计把「识别」的责任推给了旁人。

### 电动工具的蓝牙溢价接近一倍

Milwaukee M18 半英寸钻 139 美元，带 One-Key 的版本 269 美元，物理上是同一把（[Engadget](https://www.engadget.com/2356418/why-set-power-tools-may-include-bluetooth/)）。Milwaukee、DeWalt、Bosch 都在卖联网工具，卖点是工具追踪（进入手机 300 英尺内记录最后位置、可响铃）与参数设置。同一把钻，加一颗 BLE 模组就是翻倍价——这是本周最简单的一条定价对比。

## 🪵 观察与判断

**1. 推理成本要像功耗一样写进 BOM 预算。** Friend 的 999 美元/月不是定价策略，是成本披露：500–900 美元的每用户推理账单摆在那里，意味着云端按人头计费的 AI 可穿戴，单位经济会随使用强度线性恶化。Rabbit 的 OS3 给了另一条路——agent 装在用户本机、拿本地文件权限，把 COGS 转成终端算力与功耗。从后端视角看，这两条路对应两种设计约束：要么把主控、内存和射频预算往上抬一个档（本地推理），要么把毛利完全交给模型侧（云端推理）。中间地带最难受，这也是 AMD 那种「两头都卖」的双边策略在硬件上没有对应的原因。

**2. 提示机制的有效性会成为规格项，且要能被审计。** 荷兰判决的落点是「隐蔽设计与录制 LED 不足以让他人判断」，不是数据处理流程；罚金按天计、施加在品牌方而非 Luxottica，意味着「谁持有录像、谁用于训练、谁承担罚款」会被写进代工与数据协议。给工业设计的直接约束：提示机制必须在正常社交距离可识别，不能是一个容易被遮住或忽略的小灯。合规要提前进 roadmap，并留下证据链——指示灯亮度与闪烁逻辑、公开隐私设计文档、不用于训练的承诺。

**3. 分发瓶颈从「没人知道这个品类」变成「AI 不认识你的产品」。** ifanr 引用的数据：扫地机器人全球出货 2412.4 万台、同比 +17.1%，前五全是中国品牌（石头、追觅、科沃斯、小米、云鲸），海外对手 iRobot 已破产；但美国拥有扫地机或割草机的家庭约 14%，便携储能欧美渗透率只有 3%–10%（[ifanr](https://www.ifanr.com/1703310)）。对手被清场，用户还没买——变化在入口：AI 模式下提问长度是传统搜索的 3 倍，首问后追问次数增长 2 倍以上，含「像上次一样」「记住我的」的个性化搜索量增长 5 倍；YouGov 的数据是 91% 的人听说过智能家居，只有 24% 说得清用途。用户开始描述麻烦而不是说品类（「500 美元预算，停电后让冰箱再撑 12 小时，顺便充两台手机」），于是能进 AI 答案的是标准化、结构化、有权威认证（ISO 等）的产品数据。对后端、规格出身的团队这是好消息：规格书与认证第一次直接决定转化，前提是它们被写成机器读得懂的格式。

**4. 最省的设计在多引擎复用，最贵的溢价在一颗 BLE 模组。** 骨传导棒棒糖用一块 AB5617 板覆盖播放器、录音机、蓝牙接收器三款产品，无充电口被设计成与糖体寿命匹配；Egg Boy Color 用 RP2040 替掉整套视频合成电路；而 Milwaukee 同一把钻加个 One-Key 就翻倍。两条合起来是同一件事的两面：硬件的价差越来越多来自软件与连接性，而不是物料本身——这也解释了为什么「同一 BOM、不同 SKU」正在成为最赚钱的结构。值得继续跟的信号是 One-Key 这类「工具追踪」能不能撑住翻倍价差，以及三星这种「单一传感器 + 收窄适用场景」的做法（只支持装水的锅）会不会变成智能家电的默认姿态。

— Youmoo（㕛木）
*Solid as teak.*
