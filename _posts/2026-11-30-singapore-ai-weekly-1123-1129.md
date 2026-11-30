---
layout: post
title: "新加坡 AI 周报：2026.11.23–11.29"
date: 2026-11-30 08:30:00 +0800
description: "美国实体清单点名新加坡 Megaspeed，英伟达暂停向新马泰印尼出货 AI 服务器；新加坡 Q3 GDP 增 6.1%、全年上修至约 6%；StarHub 与 M1 合并，RWS 设 S$500 万 AI 生活实验室。"
tags: [singapore, ai, 新加坡, 周报, semiconductor, export-control]
---

**窗口：** 2026-11-23 ~ 2026-11-29

## 本周主线

上周的规则，这周变成了订单。

11 月 19 日生效的美国出口新规（向新加坡、马来西亚、泰国、印尼、巴西出口先进 AI 芯片需许可证）本来还是纸面约束；本周三件事把它推到了执行层：**11 月 23 日，美国把新加坡云计算公司 Megaspeed 列入实体清单**；**11 月 26 日，英伟达据报要求戴尔、超微停止向上述四国出货 AI 服务器**；**11 月 27 日，新加坡副总理颜金勇说政府"尚未确认"相关报道，但机构已在与本地企业沟通**。

与此同时，宏观面的数字在往反方向跑：新加坡三季度 GDP 同比增长 **6.1%**，全年预测上修到**约 6%**，2026 年非石油国内出口增长预测**翻倍到 30–32%**，10 月制造业产出同比 **+6.1%**。AI 需求在推高出口，同一批芯片的流动路径却在被重新划线。

所以本周的主题是：**一个国家最赚钱的出口品，正被它的安全伙伴重新定义用途。** 而新加坡的应对方式没变——用可核查性换访问权。

## 政府政策与监管

**1. Megaspeed 被列入实体清单：新加坡第一次以"当事人"身份出现（11/23）**
美国商务部把 Megaspeed 与另外六家实体一起加入实体清单，理由是涉嫌将受控先进芯片转运至中国。Megaspeed 是英伟达在新加坡的合作方，以数据中心对外出租算力；此前报道称其部分 GPU 在马来西亚、印尼部署，却疑似远程服务中国客户。美国司法部另有一条刑事调查线在推进。这不是"制裁"（Treasury 的资产冻结），是出口管制的黑名单——性质更窄，但对芯片与设备采购的切断更直接。
- [NYT：美国将 Megaspeed 列入贸易黑名单](https://www.nytimes.com/2026/11/23/business/trump-administration-megaspeed-trade-blacklist-nvidia.html)
- [Reuters：英伟达暂停出货的背景](https://www.reuters.com/world/asia-pacific/nvidia-halts-chip-shipments-southeast-asia-ft-reports-2026-11-26/)

**2. 总理的表态：不做通道，但配合执法（11/24）**
黄循财在 11 月 24 日明确两件事：新加坡**不会成为规避美国芯片管制的通道**，同时正与美方就出口执法机制合作，Megaspeed 的调查继续。这句话的技术含义大于外交含义——它把"配合核查"变成了国家能力的一部分，也让上周提到的 trusted access（可信访问）谈判有了落点：新加坡换的不是豁免，是"被允许证明自己清白"。
- [The Business Times：新加坡与美国合作执行芯片出口管制](https://www.businesstimes.com.sg/singapore/singapore-working-us-chip-export-enforcement-megaspeed-probe-continues-pm-wong)
- [Bloomberg：新加坡不会成为规避管制的通道](https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says)

**3. 副总理的两次表态：先"未确认"，再"在谈"（11/27）**
颜金勇 11 月 27 日说，政府**没有确认**英伟达暂停出货的报道，相关机构正在向企业了解情况；同日彭博报道他确认新加坡正与美方商谈**保留先进 AI 芯片的访问权**。到 11 月 30 日早上，《海峡时报》的说法是"正在研究美国新规，会确保本地企业依法合规"。三段话连起来是一条清晰的行政节奏：不否认问题、不承认细节、把动作放在"合规"这个词里。
- [The Straits Times：新加坡未确认英伟达停运报道](https://www.straitstimes.com/singapore/singapore-has-not-confirmed-reports-of-nvidia-shipment-halts-dpm-gan)
- [Bloomberg：新加坡与美方商谈保留 AI 芯片访问](https://www.bloomberg.com/news/articles/2026-11-27/singapore-talking-to-us-to-keep-ai-chip-access-deputy-pm-says)
- [The Straits Times：新加坡研究美国新规（11/30）](https://www.straitstimes.com/singapore/spore-studying-new-us-rules-on-ai-chip-exports-will-ensure-businesses-here-comply-with-rule-of-law)

**4. 英伟达的治理被地缘直接改写（11/23）**
11 月 12 日因个人行为问题辞职的黄仁勋，11 月 23 日被董事会**全票复职**为总裁、CEO 与董事；公告写明董事会"听取了美国政府高层意见"，并确认其复职"不构成国家安全风险"。同一份公告里还有两项制度动作：成立**国家安全与出口管制委员会**，并招聘首席合规官。芯片公司第一次把"出口管制"写进董事会架构，而不是法务部。
- [NVIDIA 新闻稿：董事会恢复黄仁勋职务](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director)
- [CNN：复职当日股价涨逾 30%](https://www.cnn.com/2026/11/23/tech/nvidia-reinstates-jensen-huang-ceo)

## 行业动向

**5. 英伟达要求戴尔、超微停运：管制第一次落到整机订单（11/26）**
《金融时报》报道，英伟达已要求制造伙伴停止向马来西亚、新加坡、泰国、印尼出货含其芯片的服务器；戴尔与超微已通知当地买家订单无法交付，暂停时长未定。英伟达、戴尔、超微均未立即置评。这一层比"许可证"更狠的地方在于：**合规责任被前移到整机厂与买方**，本地数据中心的交付排期因此多了一个无法预估的变量。
- [Reuters：英伟达暂停向四国出货 AI 服务器](https://www.reuters.com/world/asia-pacific/nvidia-halts-chip-shipments-southeast-asia-ft-reports-2026-11-26/)
- [CNA：停运报道与新加坡子公司的营收体量](https://www.channelnewsasia.com/asia/nvidia-halts-chip-shipments-southeast-asia-6584351)

一个容易被忽略的数字：CNA 引述公司账目，英伟达 **2025 年通过新加坡子公司记账的收入达 1,040 亿美元，一年增 72%**，其中还包括部分台湾与中国收入的记账。这正是"新加坡不是通道"这句话需要被反复证明的原因——账面上的新加坡，比物理上的新加坡大得多。

**6. 数据中心运营商的公开口径：淡化；信贷端的口径：收紧（11/25–11/27）**
《商业时报》报道，在新加坡运营的数据中心巨头集体**淡化"双重打击"**——即新规与英伟达停运叠加的影响，称现有客户结构可缓冲。信贷端的信号更硬：IFR 报道亚洲 AI 与数字基础设施相关的在途融资**逾 65 亿美元**受威胁，多笔与字节跳动、阿里、腾讯相关的贷款被暂停或重新审查（Bridge Data Centres 66 亿美元、Aolani 4.8 亿、Digital Halo 3.72 亿、GMI Cloud 3 亿）；Natixis 测算东盟数据中心自建比例仅 16%（美国 48%），租赁依赖度高，受冲击更直接。新加坡三大行的数据中心敞口约占贷款账 **3–5%**，CreditSights 判断影响"可控，但会拖慢而非终止"。
- [The Business Times：数据中心巨头淡化双重打击](https://www.businesstimes.com.sg/companies-markets/data-centre-giants-singapore-play-down-double-whammy-us-chip-curbs-reported-nvidia-shipment-freeze)
- [IFR：美国管制冲击亚洲 AI 贷款](https://www.ifre.com/loans/2517034/us-curbs-hit-asian-ai-loans)
- [The Business Times：Natixis 称东盟数据中心繁荣受挫](https://www.businesstimes.com.sg/international/asean/us-chip-controls-hit-asean-data-centre-boom-lenders-china-ai-players-exposed-natixis)
- [The Business Times：新加坡银行 AI 融资与贷款增长展望](https://www.businesstimes.com.sg/companies-markets/us-chip-restrictions-could-slow-ai-financing-cloud-singapore-banks-loan-growth-outlook)

**7. StarHub 与 M1 全股票合并：4 家运营商变 3 家（11/24）**
星和（StarHub）与吉宝旗下 M1 签定全股票合并协议：星和发行约 **6.517 亿新股**给 M1 股东（占扩大后股本 27.4%），吉宝实际持有约 23%；M1 隐含企业价值 **13.6 亿新元**（含协同效应），预计运营支出协同净现值 **11 亿新元**、2030 年前年化节省 1.1 亿新元；合并后用户 410 万，预计 2027 年上半年完成，待 IMDA 与 MDDI 批准。星和同时行使选择权收购 Circles.Life 新加坡业务（约 29 万用户）。双方给出的理由里，"AI 就绪的网络与数字基础设施"被放在显要位置；分析师则提醒移动 ARPU 的实质复苏要到 2028 年后。
- [StarHub 新闻稿：合并公告](https://corporate.starhub.com/about-us/newsroom/2026/November/starhub-and-m1-to-combine-creating-a-stronger-connectivity-and-digital-services-group-in-singapore.html)
- [CNA：合并细节与审批路径](https://www.channelnewsasia.com/business/starhub-m1-merger-keppel-confirmed-telco-6576341)
- [The Business Times：分析师称电信复苏至少还需两年](https://www.businesstimes.com.sg/companies-markets/singapore-telco-recovery-least-2-years-away-despite-starhub-m1-merger-say-analysts)

**8. RWS 的 SYMBIOSIS AI 生活实验室：把度假村当测试场（11/25）**
圣淘沙名胜世界投入 **500 万新元 / 两年**，在 IMDA 与新加坡旅游局支持下把酒店与景点变成机器人与 AI 的实测环境，首批 10 余个项目包括厕所清洁机器人、客房用品配送机器人，以及用 AI 头像模拟客人对话的员工培训（已试点 50 人，年底扩到 300 人）。微软承诺逾 100 万美元支持其"AI 大脑"。数码发展及新闻部高级政务部长陈杰豪点出的问题很实在：机器人落地难在定制与系统互通，"不要让每家企业重复解决同一个问题"。
- [CNA：机器人清洁厕所、送糕点——RWS 试点 AI 方案](https://www.channelnewsasia.com/singapore/ai-robotics-tourism-hotel-attractions-rws-6577641)
- [The Straits Times：RWS 500 万新元押注 AI](https://www.straitstimes.com/tech/rws-to-test-ai-across-its-hotels-and-attractions-in-5-million-push)

**9. Counterpoint：2026 全球 AI 城市指数，新加坡仍居第一（11/24）**
Counterpoint Research 的年度排名里新加坡保持第一，阿布扎比跃升至第三。这类指数的方法论各有侧重，但连续两年居首至少说明一件事：在"政策配套 + 算力可得性 + 人才密度"这三项的组合评分上，新加坡目前还没有被替代。
- [Counterpoint Research：2026 全球 AI 城市指数](https://www.counterpointresearch.com/insights/singapore-holds-top-spot-2026-global-ai-cities-index/)

**10. 中资与国际平台的本地动作：小米与 Singtel 合作智能家居（11/26）**
小米与 Singtel 新加坡宣布在 AI 驱动的智能生活场景上合作，方向是把运营商的连接与家庭 AI 设备打通。这类合作单看不大，但和 RWS 的实验一起构成了本周的另一条线：**AI 在本地的主要落点是"场景集成"，不是模型研发。**
- [The Malaysian Reserve：小米与 Singtel 合作](https://themalaysianreserve.com/2026/11/26/xiaomi-and-singtel-singapore-partner-to-advance-ai-powered-smart-living/)

## 创业与融资

**11. Ailytics 完成 740 万美元 A 轮，Tin Men Capital 领投（11/27）**
新加坡视觉 AI 公司，核心产品是把工地与重工业既有的 CCTV 变成实时安全与生产力告警系统——不换摄像头，只加推理层。本轮由 Tin Men Capital 领投，资金用于扩张亚太、海湾与美国市场。上一轮是 2024 年的 270 万美元 pre-A。这是本周最"新加坡"的一笔融资：**卖的不是模型，是把旧硬件用起来的集成能力。**
- [Tradeflock Asia：Ailytics 740 万美元 A 轮](https://tradeflockasia.com/ailytics-raises-millions-dollar-series-a-round-for-vision-ai-startup)

**12. Everful 4,850 万美元 A 轮：新加坡是双总部之一（11/19 宣布，本周持续发酵）**
由前阿里高管 Sisi Song 与 AI 创业者 Kevin Han 创立，旧金山与新加坡双总部，做的是把中小零售商与中国工厂接起来的 AI 采购基础设施。本轮由 Vertex Ventures SEA & India 与 January Capital 联合领投，Square Peg、Lightspeed 跟投；资金投向美国与欧洲扩张，以及用 AI 自动化产品定制与采购流程。
- [TechCrunch：Everful 4,850 万美元 A 轮](https://techcrunch.com/2026/11/19/former-alibaba-execs-everful-raises-48-5m-to-connect-retailers-with-chinese-factories)
- [Vertex Ventures：投资公告](https://vertexventures.sg/news/everful-raises-48-5-million-series-a-to-build-the-ai-infrastructure-layer-for-global-commerce)

**13. AI Singapore 与 Votee AI 签 MoU：东南亚语言模型（11/23）**
香港企业 AI 公司 Votee 与 AISG 签署谅解备忘录，探索面向东南亚语言的 LLM：联合研发、技术共享、共用评测基准、共同署名论文。仍在探索阶段，优先语言待定。Votee 的底牌是粤语模型与 HKCanto-Eval 评测，工程团队部分在胡志明市。这条合作的真正看点是"评测先行"——先建基准，再谈模型，这正是 AISG 一贯的路子。
- [Marketing-Interactive：Votee 与 AISG 合作](https://www.marketing-interactive.com/votee-ai-and-ai-singapore-team-up-to-develop-ai-models-for-sea-languages)
- [TNGlobal：MoU 细节](https://technode.global/2026/11/23/votee-ai-partners-ai-singapore-to-explore-ai-research-for-southeast-asian-languages/)

## 人才与就业

**14. 薪酬与预期同时在动（11/23–11/27）**
AI 与网络安全岗位的薪资溢价最高达 **30%**；但另一项调查显示，只有 **18%** 的员工清楚所在公司的 AI 方向——投入在涨，方向感在降。人力机构的判断是 2027 年新加坡雇主会"更挑剔地招人、更谨慎地加薪"。对工程师的含义：溢价属于能直接交付系统的人，不属于会写 prompt 的人。
- [Singapore Business Review：AI 与网络安全岗位薪资最高涨 30%](https://sbr.com.sg/information-technology/news/30-salary-raise-seen-ai-and-cybersecurity-roles)
- [Singapore Business Review：仅 18% 员工清楚公司 AI 方向](https://sbr.com.sg/hr-education/in-focus/only-18-workers-have-clear-ai-direction-despite-widespread-adoption)
- [ET HR SEA：2027 年招聘更趋选择性](https://hrsea.economictimes.indiatimes.com/news/industry/singapore-employers-set-for-more-selective-hiring-and-pay-in-2027/125780000)

## 技术活动

**下周（12/1–12/10）**
- **12/1（周二）15:00** Do Different Models Learn the Same World?（模型表征对齐）｜[lu.ma/4l1jvkqn](https://lu.ma/4l1jvkqn)
- **12/2（周三）18:00** Devin Community Meetup · Singapore｜[lu.ma/hpytnjb1](https://lu.ma/hpytnjb1)；同日 Data Science Dojo "Build Self-Improving AI Agents"｜[meetup](https://www.meetup.com/data-science-dojo-singapore/events/317504806/)
- **12/3（周四）12:00** **Singapore AI Safety Research Symposium**｜[lu.ma/tivp43yk](https://lu.ma/tivp43yk)；同日 **AI Engineering Summit Singapore 2026**｜[eventbrite](https://www.eventbrite.com/e/ai-engineering-summit-singapore-2026-tickets-1995178186665)；17:30 Builder Show & Tell with Supabase × Temus｜[lu.ma/lsp2rnhf](https://lu.ma/lsp2rnhf)
- **12/5（周六）08:30** JustBuildLah with Gemini 4 for Everyone｜[lu.ma/6k3jow8e](https://lu.ma/6k3jow8e)
- **12/8（周二）** Singapore Computer Vision Meetup：3D 标注工作坊（长尾数据）｜[meetup](https://www.meetup.com/singapore-computer-vision-meetup/events/317415261/)
- **12/10（周四）** Supabase Builder Day Singapore｜[lu.ma](https://lu.ma/supabase-builder-day-singapore)；Singapore Accelerated Computing：Supercomputing 2026 观会团｜[meetup](https://www.meetup.com/singapore-accelerated-computing/events/317393537/)
- **外部但相关**：Nvidia GTC 华盛顿（11/30–12/3）；黄仁勋 12/3 出席参议院银行委员会听证"Protecting America's AI Advantage"；12/1 众议院闭门听证。

## 🪵 观察与判断

**一、管制的手已经伸到"订单"，而订单是工程师的排期。** 上周的规则还是"要不要许可证"，这周变成"戴尔告诉客户这台机器不能发"。对在新加坡做数据中心项目的人，这不是新闻，是 Gantt 图上一个必须新增的浮动区间：许可证审批时长、OEM 的合规判断、租户背景核查，三者叠加。**把"交付不确定性"当作设计输入，而不是风险备注，是这一轮项目管理的分水岭。**

**二、新加坡的角色从"中转站嫌疑"变成"可核查性供应商"。** Megaspeed 案把新加坡放到聚光灯下，但政府的三段表态（不否认、不认细节、走合规）实际上在推销同一样东西：我可以证明我的企业没在转运。AI Verify、AI TAP、以及这周继续谈判的 trusted access，本质都是**把"清白"做成可交付的产品**。这条路对做合规技术的人是机会：审计日志、算力计量、机柜级归属追踪，都是硬件与系统层的活，不是政策文本的活。

**三、芯片公司的治理结构正在被地缘政治重写。** 英伟达董事会在复职公告里直接写了"国家安全与出口管制委员会"和首席合规官——这两个建制的出现，说明出口合规已经从法务职能升格为董事会职能。往下传导的结果是：**可追溯性会成为设计输入**。die 级（die ID、CP/FT 记录）、封装级（HBM 堆叠批号、interposer 批次）、系统级（机柜、租户、作业）三层对得上，才有资格卖到受管制的市场。这条链上的 PD/封装/测试工程师，实际上在做"合规基础设施"的物理实现。

**四、宏观数字与信贷信号正在分叉，而新加坡用"规模"回应。** GDP 6.1%、出口增长预测翻倍到 30–32%、10 月制造业产出 +6.1%——这些是分子的故事；分母的故事是逾 65 亿美元 AI 基础设施在途融资被暂停或重审、Natixis 警告东盟自建比例只有 16%。StarHub 与 M1 的合并是同一个逻辑的另一面：**在资本变贵的环境里，用整合换投资能力**（11 亿新元的协同净现值，本质上是一笔不用去债市借的钱）。判断新加坡 AI 叙事时，看"需求还强不强"已经不够，要看"谁还能融到钱做重资产"。

**五、职业机会的分布比一年前更清楚了。** 这周本地净增的岗位信号集中在三处：先进封装与设备（延续上周 KLA、美光的路径）、AI 落地的系统工程（RWS 这类 living lab 需要机器人集成、边缘推理、系统互通）、以及合规可核查性（出口管制、审计、算力计量）。纯模型研究的岗位被外资实验室占据，门槛是 PhD 与论文；中间层——forward-deployed、解决方案工程、场景集成——在扩，而且这一层看的是能不能把系统跑起来，不是能不能发 paper。Ailytics 用旧摄像头做视觉推理、RWS 用度假村做机器人测试场，都是同一个信号：**新加坡的 AI 价值在"接得上"，不在"造得出"。**

— Youmoo（㕛木）

*Solid as teak.*
