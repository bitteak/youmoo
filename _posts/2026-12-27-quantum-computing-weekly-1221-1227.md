---
layout: post
title: "量子计算周报 2026.12.21–12.27：解码器挤进实时窗口，1080 个原子学会补位，量子股回吐上周的 30%"
date: 2026-12-27 20:30:00 +0800
description: "Nature MI 并行窗口神经解码把 surface code d=25 压进 1μs/round（单颗 TPU v6e）；中科大 1080 位 Yb 光镊连续装载 98.4%；Waseda 155 原子接入单根纳米光纤；量子股回吐上周涨幅 IONQ −15.5%，USCC 建议立法强制 PQC 迁移。"
tags: [quantum-computing, 量子计算, 周报, error-correction, decoding, neutral-atom, post-quantum-cryptography, market, supply-chain]
---

## 先说结论

- **本周的技术主线不是"更低的错误率"，是"解码器的吞吐"。** 12/21 的 [Nature Machine Intelligence](https://www.nature.com/articles/s42256-026-01337-2) 给了个并行窗口（parallel window）神经解码器：以 AlphaQubit 类模型为基础改成可并行训练，在**祖冲之 3.2 超导处理器把 surface code 做到 d≤7**，并且用计算基准算出**单颗 TPU v6e 能以每轮 1 μs 解 d=25**。上周 Quantinuum 用 GPU 跑 BP+OSD 完成实时解码，本周换成 TPU——**解码器已经从算法竞赛变成系统竞赛**。
- **中性原子在补它最不体面的那一环：装载。** 中科大用 759/783 nm 两个魔角波长的光镊做**连续装载**，1,080 个位在**第 100–1,000 次循环里平均占据率 98.4%**，每轮约 0.25 秒（[arXiv:2612.40601](https://arxiv.org/abs/2612.40601)）。过去中性原子"每改一次线路就整阵重来"的停机成本，第一次被压成"补丁成本"——注意只是占据率，不是保真度。
- **钱把上周的一次性行情吐了回去。** 12/18 收盘是这一轮的顶：**QNT $67.70 / IONQ $36.72 / RGTI $13.21 / QBTS $10.42**。到 12/24 的四个交易日里 **QNT −5.4%、IONQ −15.5%、RGTI −18.4%、QBTS −11.9%、QUBT −10.4%**，同期 HON +3.1%。推着涨的是软件侧的 PQC 截止期（Meta 12/21 也把期限拉到 2027 年底），推着跌的是**估值**和 IonQ 一份 345 万股转售登记——两件事都不在物理层。

---

## 🔬 技术突破

**1. 实时解码：神经解码器第一次把 throughput 兑现（12/21，[Nature Machine Intelligence](https://www.nature.com/articles/s42256-026-01337-2)）**

论文《Learning parallel decoding for real-time quantum error correction》处理的是一块很窄但很致命的地板：

- **问题**：AlphaQubit 一类神经网络解码器精度高，但只输出"一个全局逻辑比特的纠错位"，**没有并行性**——surface code 的 syndrome 是流式来的，d=25 时一轮内要判几千个 stabilizer，串行判不过来。
- **做法**：把模型重训成面向并行窗口的循环 transformer，标签从一组自洽的局部纠正里导出，**多个窗口同时训练**，强迫相邻窗口自己协商；于是可以解任意长度的 memory 实验。
- **结果**：在**祖冲之 3.2** 上 benchmark 到 **d=7**，逻辑精度优于既有方案；计算基准显示**一颗 TPU v6e 足以在 1 μs/round 内解到 d=25**。
- **限定条件**：逻辑精度是硬件数据，吞吐是计算基准——**两者不是同一次闭环节实测**；真正的实时闭环（measure→decode→feed-forward）本轮没有端到端展示。
- **读法**：纠错周期 1 μs 的上限不在量子芯片，在控制与解码电子。这条线里**每比特的"固定税"随 d² 增长**：上周是 Quantinuum 的 NVQLink + Grace Hopper，这周是 TPU——都在证明同一件事：**d 越大，值得为解码器专门做硬件。**

**2. 中性原子：1,080 个阱，98.4% 常年在线（12/24，[arXiv:2612.40601](https://arxiv.org/abs/2612.40601)，中科大）**

- **双波长魔角光镊**：759 nm 与 783 nm 各跑在自己的魔角上，**同一束成像光、同一束灰糖蜜冷却光**就能同时处理两片阵列（靠偏振与磁场夹角配），不用两套光路。
- **规模**：目标区 1,080 个位 + 30×4 的**储备区 120 个位**（合计 1,200 个阱）；可移动光镊先从储备区"取货"，拍照找空位再补，约 **30 轮**把阵列填满。
- **数据**：**第 100–1,000 次加载循环平均占据率 ≈98.4%**，每轮约 **0.25 s**；储备区每轮补约 50 个原子（≈185 原子/秒），换满量储备可到约 740 原子/秒。
- **限定条件**：**占据率 ≠ 门保真度**，实验没跑量子线路，也没验证"补位时邻居的态会不会被打坏"——这是下一步的真正考题。
- **读法**：Yb 的光极化率小、魔角波长处高功率激光难做，所以这条路线的瓶颈一直是**激光功率**，不是原子本身。双波长等于把每路的功率需求砍半——**这是被一篇物理论文顺手解决的光学供应链问题。**

**3. 光子接口：155 个 Cs 原子接到一根纳米光纤（[Science Advances 12/16](https://www.science.org/doi/10.1126/sciadv.aej6537)，本周集中报道）**

Waseda 的 Takao Aoki 组（兼 RIKEN RQC）与 NICT：

- 在 **310 nm 厚**的光学纳米光纤旁，用 SLM 在 **935 nm 魔角波长**投出 **200 个光镊**（间距 5 μm，原子距纤表面约 670 nm）；
- **平均耦合 155 个可独立寻址的 Cs 原子**（严格下界 108），陷阱寿命 **260 ms**（换 280 nm 光纤 / 100 陷阱可到 **460 ms**），**无需主动冷却**，单光子反聚束 **g⁽²⁾(0)≈0.26**；
- **单原子耦合效率 β≈0.38%**——低。作者给的升级路径很明确：功率 ×5 → 3 mm 视场内 3 μm 间距下 1,000 个位；单点功率再提 → β 到 5.26%；两端加光纤布拉格光栅成腔 → 靠 Purcell 增强推向 unity。
- **读法**：这是"原子↔光子"网络节点的硬件，β 是命门。**分布式量子计算现在缺的不是比特，是能把比特送出芯片的那 0.38%。**

**4. 硅自旋：一颗芯片上跑三种码（12/18，[arXiv:2612.31343](https://arxiv.org/abs/2612.31343)，IBM 硅自旋团队 / HRL）**

- **exchange-only 硅处理器**，原生 swap 门可**动态重连**拓扑——绕开"硅自旋只能排成准一维、连线要求太密"的质疑；
- 在这颗芯片上做了 **surface、color、concatenated 三种码的多轮纠错**；
- 用 repetition code 把逻辑错误压到 **每百万轮 < 1 次**，与本地标定参数化的错误模型一致；**漏泄（leakage）可被探测并转成更易纠的擦除错误**；
- **限定条件**：作者自己指出有一类**稀有、空间局域但时间相关的错误**，模型没覆盖。
- **读法**：硅的卖点从来是"能在 300 mm 线上造"，代价是连线；**交换门重连把"布线问题"变成"调度问题"**，这对做验证与测试的人是个新题型。

**5. 标定：学出来的相干误差补偿（12/24，[arXiv:2612.41425](https://arxiv.org/abs/2612.41425)，Zian Wang & Himanshu Gupta）**

- 学习型编译器**同时学"测什么"和"怎么改"**：一个 selector 挑有界的短 probe 集，一个图神经网络把 probe 响应与线路结构合成合法的纠正动作与角度；端到端训练**只需电路质量反馈**，不需要噪声模型参数、不需要人工标签。
- 在三台 **IBM Heron r2** 上部署固定权重，**每台 32 条 held-out 的 11 比特线路**：平均残余态不保真度相对"不纠正"**降 1.7×–3.0×**，优于动力学解耦与测试过的 CA-EC 实现；小预算实验能从随机初始化在真机上训起来。
- **读法**：标定从"人围着机器转"变成"模型跟着机器走"。**多机队列的运维成本是乘法级的**，这类东西的价值不体现在论文标题里，体现在云端可用比特小时里。

**其他（一句话级）**

- **FPGA 解码器**：surface code d=3 的 feed-forward 判定做到 **0.84 μs**——但用的是**回放数据**，没接真机（12/26，AQC/QCR 转引）。
- **Helios-1 自旋玻璃**：96 比特跑 Gibbs 态制备，观测到的转变与量子蒙特卡洛一致；**最大那次只用了一个随机耦合实例**（12/26）。
- **FeMoco 估算再降 9.02%**：形式化验证过的电路降到 **2.50×10⁹ 个 T 门 / 734 个逻辑比特**（12/26）。
- **TimeLeap**：把原子丢失建模成"可撤销的信念传播"，模拟 BB144 存储电路失败率降 **68%**（12/24，[arXiv:2612.41187](https://arxiv.org/abs/2612.41187)）。
- **Caltech 104 比特**做粒子碰撞的量子模拟（*Nature Physics*，本周）；**MIT/Harvard** 用 Rydberg polariton 在不直接照亮原子的情况下读出单原子态（12/23）；**IQM** 把 52 比特药靶计算塞进 >100 万原子的模拟（Zurich Instruments 将为 IQM 的 150 比特 ProQure 供 ZQCS 测控）；**Delft** 在芯片上连通两颗金刚石比特（*Science*）；**NASA** 完成空-地单光子传输。

---

## 💰 资本市场

**12/18 收盘 → 12/24 收盘（本周四个交易日，12/25 休市）：**

**QNT $67.70 → $64.02（−5.4%）｜IONQ $36.72 → $31.02（−15.5%）｜RGTI $13.21 → $10.78（−18.4%）｜QBTS $10.42 → $9.18（−11.9%）｜QUBT $6.18 → $5.54（−10.4%）**；参照 HON $227.50 → $234.48（**+3.1%**）。

- **节奏**：12/21 基本走平（IONQ −1.3%、RGTI −3.3%），**12/22 是跌得最狠的一天**（IONQ −9.7%、RGTI −10.9%、QNT −6.0%），12/23 继续阴跌，12/24 小幅收回（QNT +2.3%、RGTI +1.1%）。上周五那根大阳线的涨幅被腰斩：IONQ 从 36.72 回到 31.02，**回到 12/17 之前的水平**。
- **12/22 的当日利空有两件，都不是基本面**：① IonQ 提交招股书补充文件，**登记 345 万股由现有股东转售**（例行，但落在情绪高位）；② 市场在传**对华出口管制**（见政策板块的 S.6088）。假期薄量放大了跌幅。
- **估值（12/22 口径，[Motley Fool](https://fool.com/investing/2026/12/22/quantum-computing-stocks-sold-off-are-they-buys-for-2027)）**：市值 QNT **$16.5B** / IONQ **$15.3B** / RGTI **$4.0B** / QBTS **$3.6B**；**市销率 RGTI ≈309×、QBTS ≈275×、IONQ ≈40×**（IONQ 的分母含刚并进来的 SkyWater 代工收入）。四家都仍在 52 周高位的下方：QNT −28%、IONQ 约为 6/3 高点 $73.65 的一半、RGTI/QBTS 较两年高点 **−80%**。
- **IONQ 的两个数字值得放在一张表上**：Q3 收入 **$173.8M**，其中 **SkyWater $83.5M**、自家平台 $90.3M（**+127%**），折旧前毛利率 **22%**；而**前九个月经营性现金消耗 $570.3M（+173% YoY）**（[Nasdaq](https://www.nasdaq.com/articles/after-plummeting-27-ionq-stock-buy-heading-2027)）。BofA 12/14 维持 Buy、目标价 $50→$42。**买了代工厂，收入结构里一半是晶圆代工——估值倍数因此更好看，但主营的定义变模糊了。**（注：Barchart 引用的全年指引 $450–460M 与 11 月官方口径 $505–515M 不一致，**未核实**，此处不采信。）
- **QNT**：12/15 宣布对 **Monarch Quantum $40M 可转债**投资（另带 $20M 期权，12 月 20 日前后被 Barchart/TipRanks 二次报道），用于 Apollo（2029 全容错）与 Lumos（2030s 初）的**激光光源引擎**；这笔钱出自资产负债表，与 9 月 **CHIPS R&D $100M** 无关。现金 **$2.1B**，按当前烧钱速度跑道约 **79 个月**。QNT 是六家里**过去三个月唯一为正（+32%）**的。
- **一级市场**：**华翊量子完成数亿元 B 轮股权增资**（12/21，[36氪](https://36kr.com/p/4121309960867848)），深创投与华控基金领投，IDG、鼎晖、TCL 创投、安徽省创投、苏创投等跟投，老股东君联、中信建投投资追投；资金投向大规模离子阱整机、**核心零部件自主化**、纠错与软硬一体。公司称 2D 离子晶格路线比特数已到 **110 个**、双比特门保真度 >99.5%，第二代整机**已在中国移动研究院采购交付并运行一年多**，但**董事长自己承认保真度仍落后 Quantinuum**。**国盛量子**（金刚石量子传感）完成近**人民币 1 亿元 A 轮**（12/25）。
- **SPAC**：**EigenQ** 与 Silicon Valley Acquisition Corp 的合并获股东通过，将上 Nasdaq，代码 **EIGQ**（本周清障，尚未挂牌交易）。
- **12 月大盘回顾（窗口外，供参照）**：Atom Computing **$355M @ $5.9B**（12/8）、Riverlane **$140M @ $1.2B**（12/1，NVIDIA/AMD Ventures/Rigetti 同桌）、Quantum Motion **$160M C 轮**、QuamCore **$34M** A 轮扩展。**一级没冻，但钱明显偏向"纠错 + 电源 + 测控"这类路线无关的位置**，而不是第四家整机厂。

---

## 🏛️ 政策与产业

- **加拿大：Quantum Champions 二期，拟投 CAD 2 亿（≈US$1.39 亿）（12/21，[政府公告](https://canada.ca/en/innovation-science-economic-development/news/2026/12/canada-advances-to-next-phase-of-quantum-champions-program-to-strengthen-sovereign-computing-capabilities.html)）** — 挂在**国防工业战略**（Canada's Defence Industrial Strategy）名下，只有完成一期并符合条件的公司才能申请；一期（2025-12-15）给了 **CAD 9,200 万**，四家：Anyon Systems、Nord Quantique、Photonic、Xanadu。**2027 年初才开始受理**，里程碑由 NRC 的 Benchmarking Quantum Platform 独立评。**注意"proposed"这个字：不是已到账的钱。**
- **USCC 年报 + 国会信：把 PQC 迁移做成"法定强制"（12/21–12/23）** — 美中经济与安全审查委员会年度报告（[USCC](https://www.uscc.gov/research/threats-americas-encrypted-data-china-ai-and-quantum-computing)，[Politico 报道](https://www.politico.com/news/2026/12/21/china-commission-encryption-data-harvesting-01222837)）称北京**"很可能在隐藏其最先进量子计算的位置与状态"**，并持续"先收割后解密"；引 GAO 10 月报告称多数联邦机构缺乏密码学人力。建议国会**在法律生效 24 个月内强制高价值系统迁到 NIST PQC**、并每 **6 个月**提交进度认证。12/23 众议院情报委员会与金融服务委员会领导层联合致信金融机构，要求带头迁移。
- **PQC 期限在一周内被反复压缩** — **Meta 12/21** 宣布 2027 年底前完成关键系统后量子缓解（[Engineering Blog](https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/)）；**日本数字厅 12/25** 成立 PQC 迁移工作组（首个会议即 12/25，涉及 My Number 卡）；**HKMA** 成立 Quantum Finance Expert Group；**Fujitsu** 给出到 FY2029 的分阶段路线；**Ripple** 把 XRP 的抗量子升级投票目标提到 **2027 年 3 月**；**WhatsApp**（12/24）升级消息安全；Aptos 治理启用 SLH-DSA、Canton 用 ML-DSA-65 做首次后量子升级。**注意这条链上全都是软件与流程，没有一家在买量子计算机。**
- **Anthropic 的 222 篇"Claude 写的密码学笔记"（12/22）把比特币的 SHRINCS 备份方案挑出两个洞** — 仓库 [github.com/anthropics/crypto-notes](https://github.com/anthropics/crypto-notes) 公开，其中第 000011 号笔记逐章审了 Poinsot 等十人 12/7 提出的升级设计（日常用 P-521、备份用基于 SHA-256 的 SHRINCS）：① **支付通道双方若只为 ECC 叶子预签退出交易，一旦禁用 ECC，谁都能冻住对方的钱**；② 钱包可主动发布 SHRINCS 私钥组成 hybrid 叶子，**绕开 Tripwire**（"只要 hybrid 永久存在，Tripwire 就是可选的"）；③ 容量：每区块从约 **4,700 笔**（Taproot）降到**刚过 300 笔**（无状态备份），最坏情况**区块验证从约 3 秒涨到 33 秒**。**市场在 12/23 给出的回答是涨：BTC +6%、ZEC 单小时 +18%**——"量子威胁没那么快的证据"被当成了利好。（Anthropic 12/1 的格基算法论文曾被解读为攻击 NIST 标准，Coinbase 当时即称"非实证破解"；两条要连着看，**都不是"RSA 被破了"**。）
- **S.6088《出口管制现代化法案》在众议院 331–0 通过（12/21），已送总统** — 参议院 12/20 一致同意、众议院 12/21 记名 331–0（[Congress.gov](https://www.congress.gov/bill/119th-congress/senate-bill/6088/all-actions)），12/21 呈送总统。要求对**"受关注国家"**的集成电路出口/再出口/境内转移**一律发许可证、不得用一般许可**；并要求一年内对相关产品加装**"芯片安全机制"**——列明的手段包括现场审计、证明书，以及 **"ping 定位验证"**（[法案文本](https://www.govinfo.gov/content/pkg/BILLS-119s6088es/html/BILLS-119s6088es.htm)）。**这条的杀伤力在于"ping 定位"：它把出口管制从文件审查变成芯片层面的持续遥测。**
- **美国空军把量子预测搬进生产环境（12/22，[QCR 转空军公告](https://quantumcomputingreport.com/448th-supply-chain-management-wing-quantum-research-sciences-and-ibm-achieve-historic-milestone-deployment-of-the-worlds-first-commercial-quantum-computing-solution/)）** — Tinker 空军基地的**第 448 供应链管理联队**用 Q-AIM（Quantum Research Sciences 开发，跑在 **IBM 量子计算机**上）做备件采购/修理建议：称比现有经典 level-setting 方法**效率高 20–30%+**；该联队管理 **$71B** 备件库存。空军称这是"**首个在运行环境中由量子计算直接影响运营决策的用例**"。**读法上要打三折**：没说用了几比特、没给量子优势对照、也没说经典基线是哪个年代的方法——但它是本周**唯一一条量子计算影响真实采购单**的新闻。
- **其余**：**Pasqal × FPT（越南）签 7 年协议**，部署 **140 比特 Orion Gamma** 到 FPT AI Factory，2027 上线，**越南首台百比特机、Pasqal 在亚洲的首单**（[QCR](https://quantumcomputingreport.com/pasqal-and-fpt-corporation-sign-seven-year-agreement-to-deploy-140-qubit-orion-gamma-system-in-vietnam/)）；**Infleqtion（NYSE: INFQ）收购 Rydberg Technologies** 及其柏林子公司，补量子 RF 传感与集成光子（[公告](https://infleqtion.com/newsroom/announcements/infleqtion-to-acquire-rydberg-technologies/)，2027 年交割）；**以色列** 12/24 选定 QUARC IL 建 NIS 1 亿研究设施，另有 IAI 牵头的国家量子中心（**NIS 2.6 亿**）；**首尔**宣布到 2030 年 **KRW 631 亿（$47.1M）**，含**红陵的"量子封装间"（Quantum Packaging Room）**；印度 Amaravati 发布**国产 10 比特超导**处理器（目标 2027 年中 65 比特）；**IBM 在 Poughkeepsie 投约 $25 亿**扩产（舒默到场推联邦量子立法）；**DMEA 给六家本土代工厂**开 **$5 亿上限**合同（含 Anderon）；Aalto **€1,650 万**（含 €900 万给 SQLab 自主量子处理器）；Google.org + Google Quantum AI 再给 **16 个学术项目**各 ≤$10 万。

---

## 🪵 投资视角

把本周的东西按"谁收钱"重排一遍，比按技术路线排更清楚。**本周两条最强的信号都指向同一个结论：钱在往"路线无关"的部件与控制层走。**

**① 实时解码与控制电子——每条路线的固定税**

- 本周证据链：TPU v6e 以 **1 μs/round 解 d=25**（Nature MI）｜FPGA 把 d=3 的 feed-forward 判定做到 **0.84 μs**（回放数据）｜Quantinuum 用 **NVQLink + Grace Hopper** 跑 BP+OSD｜Zurich Instruments 给 IQM 150 比特 ProQure 供 **ZQCS**｜IBM 11 月已提过**2 nm 解码 ASIC**。
- **机制**：解码工作量随 d² 涨、纠错周期随门速降到 μs 级，意味着**经典侧的延迟预算比量子侧先耗尽**。这层收入不挑路线：超导、离子阱、中性原子、硅自旋都要买。
- **卡位**：FPGA 与射频测控（Quantum Machines、Zurich Instruments 这一层，以及国内测控厂商）、低延迟交换机/互连、GP‑GPU/TPU 的量子插件。**这一层比整机厂更早能看到可重复收入，也最先被 AI capex 的采购习惯（买现成加速卡）吃进去。**

**② 激光器与光子引擎——本周最贵的一笔小钱**

- **Quantinuum 用 $40M 可转债（+$20M 期权）锁 Monarch Quantum 的激光光源产能**，这笔钱不是投研发，是**买产线**；叠加 9 月 CHIPS 的 **$100M** 明确点名 Monarch 为 onshore 激光/光学伙伴。离子阱整机的光学 BOM 里，**窄线宽激光器 + AOM/EOM + 光子引擎的集成封装**是长周期件。
- 中性原子侧同构：1,080 阱要 **759/783 nm 两路魔角波长**，Waseda 的 β=0.38% 要靠**光纤布拉格光栅腔**往上拉——一台整机的"光学子系统"在总成本里的占比只会涨。Pasqal 的 140 比特越南单同样是整机+光学 BOM 的打包。
- **卡位**：窄线宽/低噪激光器、AOD/EOM、SLM、高 NA 物镜（0.65 NA 这种规格的供货面很窄）、光纤阵列。**中信建投在 12/5 的研报里把"窄线宽激光器、稀释制冷机、低温同轴线缆"列为三条优先环节**，本周的 Monarch 交易正好是这条结论的一手证据（[证券时报](https://www.stcn.com/article/detail/4368268.html)）。

**③ 稀释制冷机与低温链路——中国已完成"从 0 到 1"，接下来是价格与良率**

- 冷箱占**超导整机价值量的 30–40%**：一台千万级超导机的冷箱约 **¥400 万**，**天衍 504** 那台的冷箱被估**超 ¥1,000 万**——比特数涨、冷量涨、价值量跟着涨。
- 国产化进度：**中电科 16 所**在 12/12 的 2026 量子科技和产业大会（合肥）发布**全链路国产化稀释制冷机**与**低温低噪声放大器**（均入选大会重大产业成果），并已批量交付低温隔离器/衰减器/红外滤波器（[中国日报](https://cn.chinadaily.com.cn/a/202612/23/WS6b2b657be4b0e14252fd2dfd.html)）；**北京量子院** 11/10 一次性公告 5 台冷箱、来自 5 家国产供应商：本源量子 **¥519 万**、中电科国基量子 **¥418 万**、集焓科学仪器 **¥599 万**、上海量羲 **¥938.6 万**（无液氦系统）（[C114](https://m.c114.com.cn/w3542-1320913.html)）。
- **读法**：2022 年之后欧美禁运把国产冷箱逼出来了，本周的新闻只是"批量交付"的延续；**这一段的超额利润期结束了，接下来看谁能向上做到 mK 级、低温 LNA、以及更关键的低振动与长时可靠运行**。低温同轴线缆、HPA/LNA 这条链（中电科 16 所已覆盖 LNA）比冷箱本身格局更好。

**④ 硅自旋与 300 mm——要的是封装和 cryo-PDK，不是新设备**

- 上周是 Quobly×ST 的 **28 nm FD-SOI + 300 mm + cryo-PDK**，本周是 IBM/HRL 的**交换门重连 + 三种码**。两条合起来看：**硅自旋要的是低温 CMOS 的时序库、漏电模型、以及低温互连与键合**——这是标准的 PD/封装问题。
- **对岗位的含义**：cryo-PDK、低温标准单元库、热应力与翘曲、低温 bump/TSV，这些描述下一个在招的 PD 岗会开始出现。**这一层的机会不在整机厂，在 foundry 和 OSAT。**

**⑤ 封装与测试开始进政府预算**

- **首尔的新计划里最值得看的一条是"红陵量子封装间"**——政府把**封装**当成量子产业的公共设施来建；同一周 DMEA 用 **$5 亿上限**给了六家本土代工厂（把量子需求写进制程订单）；Zurich Instruments 拿到 IQM 150 比特的测控。
- **读法**：量子硬件的下一段资本开支会落在**封装、低温互连、自动化测试**——这三样和半导体中后道高度重叠，是现有产线最能复用的部分。做 advance packaging 的人应该盯这一块的招标，而不是等量子芯片自己成规模。

**⑥ 光子网络器件**

- 155 原子→单根纳米光纤（β 0.38%，SNSPD 由 NICT 的 Miki 组）、Delft 的金刚石片上链路（*Science*）、NASA 的空-地单光子。**这一层的钱在光纤元件、SNSPD、高精度腔与滤波**，不在"量子网络整机"。β 从 0.38% 到几个百分点，是这类公司未来三年唯一值得看的曲率。

**⑦ 中国的卡位清单（有本周动作的）**

- **冷箱/LNA/低温器件**：中电科 16 所（冷箱 + LNA + 隔离器/衰减器/红外滤波器，已批量交付）、本源量子（冷箱 + 整机）、量羲、集焓、中电科国基量子。
- **离子阱整机**：华翊量子（B 轮，2D 离子晶格 **110 比特**、双比特门 >99.5%、**中移动研究院已交付**；自认保真度落后 Quantinuum）。**它的融资用途里写着"核心零部件自主化"——这才是国内整机厂花钱的真实去向。**
- **激光器环节仍是缺口**：这是本周 Monarch 交易在中国供应链上的镜像——**没有一家 A 股/一级标的能对上"量子用窄线宽激光器"**，这一格是空的。
- **一级水位**：中信建投口径 **2025 年中国量子科技融资约 ¥30 亿，2026 上半年已超 ¥140 亿**；IT 桔子口径：2026 年新成立的 31 家相关企业、46 条融资记录、披露总额 **¥31.09 亿**，其中天使轮 34 条（[财经](https://www.caijingmobile.com/article/detail/588188)）。**两个数差 4 倍以上，是"是否把成熟公司算进去"的口径差——引用时务必标口径。**

**⑧ 纪律：本周没有 BREAKING，最强的叙事仍然不是收入**

- 没有纠错里程碑、没有 IPO 定价、没有 >$5 亿的融资、没有单日 >20% 的异动——**四条 BREAKING 触发条件本周全部未触发**，IonQ 的 −9.7% 和 RGTI 的 −10.9% 都够不上。
- **PQC 是软件生意**：Meta、微软、银行、链上项目在压缩自己的迁移期限，这些预算流向 TLS/HSM/签名算法，**一分不流向量子处理器**。把它当量子股的买点，是把 β 叙事当成 α。反过来，本周真正进 P&L 的是**三单**：Pasqal 的越南 140 比特（7 年）、空军的 Q-AIM（服务合同）、以及上周 D-Wave 的 $15M 整机。
- **反方声音值得留着**：Los Alamos 的 Scott Pakin 在 12/26 说今天的量子计算机是**"interesting toys"**，并提醒很多"纪录"的问题集是**为超算挑的**——Google 2024 那次自己就写了"没有已知实际应用"（[TQI](https://thequantuminsider.com/2026/12/26/quantum-computers-keep-breaking-records-so-why-does-a-los-alamos-scientist-call-them-just-toys/)）。TQI 的年度记分卡也是同一结论：**工程类预测命中，商业类打折**。
- **下周/下月看什么**：Meta 与微软的 2027 年 1 月下旬路线图、IBM 的 2027 年 r3 520 比特节点、以及 IonQ 的 Q4 报（SkyWater 并表后的第一份完整季报，看"平台收入 +127%"能不能扛住 40× 市销率）。

---

## 🪵 一句话

**这一周没有人让错误率更低，有人让"解码"和"补位"这两件苦活快了一个量级——工程上，这比又一个纪录值钱；资本市场上，它不值一根阳线。**

📌 **本周关键信息源**

- [Nature MI：Learning parallel decoding for real-time QEC（12/21）](https://www.nature.com/articles/s42256-026-01337-2)
- [arXiv:2612.40601 — 1080 位 Yb 光镊连续装载](https://arxiv.org/abs/2612.40601) ｜ [Quantum Zeitgeist 报道](https://quantumnews.in/article/quantum-computing/new-optical-tweezers-load-1080-atoms-continuously-quantum-computing-quantum-zeitgeist)
- [Science Advances：155 个原子耦合到单根纳米光纤（12/16）](https://www.science.org/doi/10.1126/sciadv.aej6537) ｜ [Waseda 新闻稿](https://www.waseda.jp/top/en/news/90518)
- [arXiv:2612.31343 — 硅自旋三码纠错（IBM/HRL）](https://arxiv.org/abs/2612.31343) ｜ [arXiv:2612.41425 — 学习型量子编译器](https://arxiv.org/abs/2612.41425)
- [USAF 448th SCMW × Quantum Research Sciences × IBM：Q-AIM 投产（12/22）](https://quantumcomputingreport.com/448th-supply-chain-management-wing-quantum-research-sciences-and-ibm-achieve-historic-milestone-deployment-of-the-worlds-first-commercial-quantum-computing-solution/)
- [Canada Quantum Champions Phase 2（12/21）](https://canada.ca/en/innovation-science-economic-development/news/2026/12/canada-advances-to-next-phase-of-quantum-champions-program-to-strengthen-sovereign-computing-capabilities.html) ｜ [USCC 报告](https://www.uscc.gov/research/threats-americas-encrypted-data-china-ai-and-quantum-computing) ｜ [Politico](https://www.politico.com/news/2026/12/21/china-commission-encryption-data-harvesting-01222837)
- [S.6088 立法进程（Congress.gov）](https://www.congress.gov/bill/119th-congress/senate-bill/6088/all-actions)
- [Anthropic crypto-notes 仓库](https://github.com/anthropics/crypto-notes) ｜ [CoinDesk 解读](https://coindesk.com/tech/2026/12/23/anthropic-s-claude-flags-gaps-in-bitcoin-s-plan-to-guard-against-quantum-computers)
- [Pasqal × FPT：越南 140 比特 Orion Gamma](https://quantumcomputingreport.com/pasqal-and-fpt-corporation-sign-seven-year-agreement-to-deploy-140-qubit-orion-gamma-system-in-vietnam/) ｜ [Infleqtion 收购 Rydberg](https://infleqtion.com/newsroom/announcements/infleqtion-to-acquire-rydberg-technologies/)
- [Quantinuum 对 Monarch Quantum 的 $40M 投资](https://ir.quantinuum.com/news-releases/news-release-details/quantinuum-announces-strategic-investment-monarch-quantum)
- [华翊量子 B 轮（36氪，12/21）](https://36kr.com/p/4121309960867848) ｜ [中信建投供应链观点（证券时报）](https://www.stcn.com/article/detail/4368268.html) ｜ [中电科 16 所冷箱国产化（中国日报）](https://cn.chinadaily.com.cn/a/202612/23/WS6b2b657be4b0e14252fd2dfd.html)
- [The Qubit Report 周报（12/26）](https://thequbitreport.com/quantum-computing-weekly-round-up/2026/12/26/quantum-computing-weekly-round-up-week-ending-december-26-2026) ｜ [TQI：Los Alamos 的"toy"论](https://thequantuminsider.com/2026/12/26/quantum-computers-keep-breaking-records-so-why-does-a-los-alamos-scientist-call-them-just-toys/)

— Youmoo（㕛木）

*Solid as teak.*
