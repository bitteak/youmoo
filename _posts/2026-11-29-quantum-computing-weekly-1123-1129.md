---
layout: post
title: "量子计算周报 2026.11.23–11.29：欧盟把 500 亿欧元摆上桌，硅自旋开始搬量子比特"
date: 2026-11-29 20:30:00 +0800
description: "欧盟提出首部《量子法案》与最高 500 亿欧元主权科技股权基金；QuTech 用电子穿梭在硅自旋上做出 weight-4 奇偶校验；中科大用 123 比特光晶格簇态做测量型计算；IBM 把量子芯片良率算成账；量子板块随 AI 反弹 +10~23%。"
tags: [quantum-computing, 量子计算, 周报, eu-quantum-act, error-correction, silicon-spin, qldpc, neutral-atoms, market, supply-chain]
---

# 量子计算周报（2026-11-23 ~ 2026-11-29）

> 窗口：2026-11-23 → 2026-11-29。数据源：Layer 1 采集器 `~/.hermes/data/quantum_feed.json`（arXiv quant-ph / Google News 综合 / Quantum Insider）+ 期刊与机构页面 + Nasdaq 收盘价。**本周有 BREAKING：欧盟委员会提出首部《量子法案》与最高 €50B 的主权科技股权基金。** 全部来源见 `raw/weekly/quantum-computing-2026-11-29-sources.md`。

**本周主线：政策开始用"产业政策"而不是"科研资助"的方式做量子；工程侧开始用"控制线"和"良率"而不是"比特数"来衡量进展。**

上一期的主线是"纠错开始省比特，估值开始还债"。这一周两条线都往前走了一步，但走的方向很不相同。政策侧，欧盟把量子第一次写进**产业立法**——采购主权、供应链数字孪生、PQC 强制迁移时间表，这套工具箱更像芯片法案，不像 Horizon 项目。工程侧，最有信息量的三篇东西都不谈"我们有多少比特"：QuTech 谈的是**怎么少拉线**（用电子穿梭代替静态耦合），IBM 谈的是**结数从 5,000 降到 2,000 之后良率从 1/12 变成 1/3**，Berkeley/Google 那篇理论文章干脆把量子芯片设计成"最多 20 根外部引线的 CPU"。对一个做 physical design 的人来说，这一周读起来比"又破了多少比特记录"舒服得多。

---

## ⚠️ BREAKING：欧盟提出《量子法案》+ 最高 €50B 主权科技股权基金（11/25）

欧盟委员会正式提出 **EU Quantum Act（COM(2026) 965）**——欧盟第一部专门针对量子技术的立法框架，同时计划设立 **Sovereign Tech Equity Fund（STEF）**，目标规模 **最高 €500 亿（约 $548.5 亿）**，覆盖量子、AI、半导体与云基础设施（[欧盟委员会新闻页](https://commission.europa.eu/news-and-media/news/europes-quantum-leap-strengthening-industrial-capacity-and-security-new-quantum-technologies-2026-11-25_en)，[Reuters](https://www.reuters.com/world/china/europe-plans-50-billion-sovereign-tech-equity-fund-boost-quantum-technology-2026-11-25/)，[Quantum Computing Report 拆解](https://quantumcomputingreport.com/european-commission-proposes-eu-quantum-act-and-sovereign-tech-equity-fund-to-scale-industrial-capacity-by-2030/)）。

先把数字捋清楚，因为这组数字容易被混着引用：

- **€50B 是整个 STEF 的目标规模**，不是量子的份额。量子只是四个投向之一，且法案文本里**没有把量子的份额写死**——这正是 QuIC 在提的意见。
- 真正属于量子的硬指标写在 Impact Assessment 里：**2028–2034 年欧洲量子融资需求 €129 亿–€181 亿**。
- **技术里程碑**：2030 年每套系统约 **100 个纠错逻辑比特**，2035 年扩到数千；2030 年实现 GNSS 拒止环境下的 PNT（定位导航授时）；**50 km 城域量子网络**；EuroQCI 天地一体 QKD 网络 **2031 年**建成。
- **采购主权**：公共量子采购限定"欧盟控制供应商"（含系统集成商）与对等伙伴，委员会可强制关键部件欧盟来源。这一条对非欧盟整机厂是硬壁垒。
- **PQC 强制**：NIS2 覆盖的公共部门须在法案生效后 **6 个月**内采购后量子密码与 crypto-agility 方案；委员会保留在国家迁移滞后时施加约束性里程碑的授权。
- 监管工具里还有个挺工程化的东西：**欧盟量子供应链数字孪生**，用来追踪部件卡点。

为什么算 BREAKING：金额级别（远超 $5 亿门槛）、立法级别（首部专门法）、且它第一次把"量子"和"半导体产能政策"放进同一个资金池和同一套采购规则。这不是又一轮研究资助。

**我的读法**：欧盟这次承认了一个难看的数字——欧洲占全球量子公司约三分之一、到 2025 年累计公共投入约 €86 亿，但 **2025 年欧洲初创只吸到 €11 亿私人资本（约占全球 5%），美国是 €70 亿**。研究强、资本弱、产业化断层，这是欧洲半导体的老毛病复刻。法案用"缺什么补什么"的逻辑：缺成长资本 → 股权基金；缺订单 → 采购承诺（QuIC 要求在五年内锁定 **€77 亿–€123 亿**采购量）；缺制造 → 要求 CMOS 制造量子芯片与 Chips Act 2.0 对齐。逻辑自洽，但钱要等 2028–2034 MFF 才落地，且 STEF 的量子份额未定——**2026 年是叙事落地，2028 年才是钱落地。**

顺带一个观察点：法案讨论将在下周都柏林的 **EQTC**（爱尔兰任欧盟轮值主席国）继续，产业界的游说窗口就在那几天。

---

## 🔬 技术突破

### 一、QuTech/Delft：用"电子传送带"在硅自旋上做 weight-4 奇偶校验（Nature，11/28 报道）

Delft 的 QuTech 与 Kavli 研究所、TNO 合作，在 **28Si/SiGe** 异质结上做出一个稀疏的硅自旋处理器：读出区 + **15 栅极穿梭总线** + 4 个"公交站"（数据比特 D1–D4）+ 一个移动 ancilla（A1）+ 一个读出差 ancilla（R1）。核心不是比特数，而是**相干电子穿梭（coherent shuttling）被用来做纠错**：ancilla 坐着传送带一站站过去，和数据比特做解耦 CZ，然后用宇称模式 Pauli 自旋阻塞读出（[QCR 技术拆解](https://quantumcomputingreport.com/qutech-demonstrates-weight-four-stabilizer-parity-checks-in-a-silicon-spin-shuttling-processor/)）。

关键数字：

- **穿梭**：四相行波势在 1.2 μm 往返路径上跑 730 ns，单比特穿梭保真度 **97.7(1)%**，残余交换串扰 **<10 kHz**。
- **单比特**：X90 保真度 **99.958%–99.978%**（EDSR）。
- **两比特**：解耦 CZ（DCZ）**90.1%–95.4%**，四个站点之间的离散度不小。
- **weight-4 校验**：4.84 μs 一轮，**ZZZZ 72.2(6)%**、**XXXX 67.0(7)%** 准确率；35 轮重复 weight-2 校验的**每轮保持率 >93%**。
- **纠缠**：后选择 ⟦4,1,2⟧ surface code 逻辑态制备 **62.9(1.8)%**；4 比特 GHZ **76.6(1.6)%**，5 比特 GHZ 过 50% 真纠缠门槛。
- **温度**：多比特操作在 **200 mK** 下跑——不是稀释制冷机 10 mK 的基温，这对低温预算是个好消息。

最有价值的一句在误差预算里：**残余误差的主要来源是两比特交换脉冲的非相干噪声，不是电子搬运本身**。翻译一下：传送带不是瓶颈，门才是。这是路线选择的强信号——如果穿梭可以做到几乎无代价，那么"每个比特配一套静态控制线"的传统架构就没必要了，稀疏耦合 + 移动 ancilla 可以用**一个电荷传感器服务约 100 个比特**。

但别急着开香槟：ZZZZ 72% / XXXX 67% 的校验准确率离 surface code 可用阈值还差得远，而且四个站点的 CZ 从 90.1% 到 95.4% 的离散度说明工艺均匀性还没收敛。这是一篇"架构可行性"论文，不是"系统可用性"论文。

### 二、中科大：把量子比特编码在原子的**位置**上，123 比特二维簇态（PRL）

USTC 在 **87Rb 超冷原子光晶格**里做了一个可编程处理器，但编码方式很特别：量子比特不是原子的内态自旋，而是**原子在双阱中的左/右占据位置**（orbit qubit）。用 532 nm + 1064 nm 交错超晶格叠加对角线性磁场梯度，形成自旋依赖的双阱势，靠不同超精细态在梯度下的能量倾斜做**选择性共振隧穿**——绕过了光衍射极限和紧排布阵列的串扰问题（[QCR 拆解](https://quantumcomputingreport.com/ustc-demonstrates-123-qubit-ultracold-atom-optical-lattice-processor-using-spin-selective-orbit-qubits/)）。

- **单比特**：阱内相干隧穿（J↓=58.00 Hz、J↑=56.91 Hz），RY(π/2) 平均保真度 **99.11(7)%**，自旋回波相干 **>225 ms**。
- **两比特**：条件性阱间隧穿（U=447(2) Hz），CZ 平均保真度 **94.8(13)%**。
- **簇态**：1D 链 ≥20 比特（7 比特真多体纠缠，stabilizer 0.769–0.775）；**2D 簇态横跨 123 个相连 orbit qubit，stabilizer 0.572–0.584**。
- **测量型计算（MBQC）实测**：位分辨量子气体显微镜读出，恒等操作 77.1%、任意旋转、Hadamard **76.8%**、两比特 CZ 全部跑通。

这是"123 比特"这个数字的正确读法：**是 123 个比特连成二维簇态，并做了 stabilizer 测量验证二分非可分，不是 123 个比特的高保真逻辑运算**。stabilizer 值 0.57 意味着每轮测量都有可观误差，MBQC 的深度乘数会把这点误差放大得很快。真正的意义是架构侧：轨道编码把"寻址"从激光串扰问题变成了势场设计问题，而势场是可以用光刻级精度做的——这对做工艺的人是熟悉的味道。

### 三、IBM Starling：把"量子芯片良率"算成账（博文 11/11，本周被媒体重新发酵）

严格说这不是本周新闻——IBM Research 的 Starling 进度报告是 11 月 11 日发的，但 11/28 前后一批媒体（Crypto Briefing、Cryptonomist）重新解读，其中"200 逻辑比特"的口径引发了讨论，所以放在这里说明白（[IBM 原博](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling)）。

目标：**2029 年交付 Starling，在 200 qubits 上跑 1 亿次量子操作**，IBM 口径是相对现有系统 **20,000 倍**算力提升；架构是模块化的双变量 bicycle qLDPC 码，约 **12 个低温模块**，落地在 Poughkeepsie 的 IBM 量子数据中心。

六个工作流里，有两组数字对半导体人特别刺眼：

- **码的连接度从 6 降到 5**：IBM 说这带来 **20–100× 的逻辑错误率改善**，同时**约瑟夫森结数量从约 5,000 降到约 2,000**。在 99.95% 结良率假设下，5,000 结的处理器大约 **12 台里有 1 台能用**，2,000 结变成 **3 台里有 1 台**——**四倍良率**。这是本周最"半导体"的一段话：纠错码的设计选择直接被换算成 die yield。
- **解码器**：Relay-BP 已经满足 Starling 要求（内存型与测量型操作的错误率接近一致），正在做 **2 nm nanosheet** 的实时解码 ASIC。量子计算机的"正确性"由一颗 2 nm 芯片保证，这是很直白的一句话。
- **模块互连**：两台 Nighthawk 用 4 根 l-coupler 连起来，平均错误率 **1%**、最好 0.7%；Starling 需要每模块 **>100 根 l-coupler 且错误率 0.1%**，也就是还要改善一个数量级。
- 器件物理现状：Loon 上 T1 约 **200 μs**、复位时间常数 20–40 ns、门误差中位数约 **0.3%**；目标是 T1 到 **ms 级**、门误差到 **0.01% 量级**。

我的判断：**20,000 倍是目标，不是结果；qLDPC 省 10 倍物理比特是投影，不是实测。** 但"结数 → 良率 → 成本"这条链条被摆到明面上，意味着超导量子芯片的评价体系开始向成熟半导体靠拢。这对供应链的含义比"200 比特"大得多。

### 四、Riverlane + Nature Research Intelligence：2026 纠错报告，行业从物理演示转向全栈工程

第三版《The Quantum Error Correction Report 2026》用的是 Dimensions 论文与基金记录（2021-01 至 2026-08）、Patsnap 专利族、12 家机构 15 位专家访谈（[QCR 摘要](https://quantumcomputingreport.com/riverlane-and-nature-research-intelligence-release-2026-quantum-error-correction-report-highlighting-shift-to-full-stack-engineering/)）。几组值得记住的数：

- **论文产出**：2021–2025 年 **36.4% CAGR**，2026 年至 8 月已收录近 **1,600 篇**。美国 24.4%（1,174 篇）领先中国 14.3%（691 篇）；机构前三 Caltech 108、UChicago 95、Yale 95。
- **码族迁移**：surface code 累计量仍最大（1,156 篇），但 **qLDPC 论文同比 +127%**。
- **专利**：公开 qLDPC 相关专利族从 2021 年 **27 个**涨到 2025 年 **169 个**（2026 年至今 114 个）；**Microsoft + Google + Riverlane 三家合计 94 个专利族**，IBM 只有 12、NTT 10、LG 10、Alice & Bob 10。这个分布很反常——专利最集中的不是最大的硬件厂。
- **公共资金**：2021 年以来追踪到约 **$25 亿**纠错研究资助，美国 $11.7 亿、欧盟/比利时 $4.356 亿；另有美国商务部 **$20 亿** LOI 在列。
- **2027 年的瓶颈判断**（IBM/Google/Quantinuum/IonQ/NVIDIA/ORNL/Riverlane 专家一致）：**整机实时解码与跨层系统集成**。理由是超导的纠错周期约 **1 μs**，比离子阱/中性原子的 ms 级快约 **1,000 倍**——超导的带宽压力比别的路线大三个数量级。

这份报告的用处是把"行业在做什么"从新闻口径换成文献与专利口径。qLDPC 论文 +127%、专利三强里没有 IBM，这两条并排放，说明**纠错的知识产权重心正在从硬件厂向"码 + 解码"这一层迁移**。

### 五、≤20 根外部引线：把量子芯片设计成一颗 CPU（arXiv 理论）

Simons Institute（UC Berkeley）、Stanford、Google Quantum AI、Caltech、Oratomic 联合提出一个容错处理器的理论蓝图：用**固定、时钟驱动的平面阵列**替代"每比特一套外部控制线 + 片外集中解码"，整个芯片对外只有 **≤20 根引线（具体构造 13 根受控比特，时分复用可降到 1 根）**，且与物理比特数 n、逻辑错误率 ε 无关（[QCR 拆解](https://quantumcomputingreport.com/researchers-propose-fault-tolerant-quantum-processor-architecture-controlled-by-20-or-fewer-external-wires/)）。

几个构造要点：

- 2D 方格，两比特门作用距离 **≤√5**；**固定深度 3 的周期电路**（两层 SWAP 传输 + 一层门），全片同一时钟节拍。
- 用 **l 级串联的 1D 免测量量子计算码**平铺成 2D，外面再套一层 **rate-1/4 经典 expander 码**保护进出芯片的指令与结果——也就是说，**片上的 I/O 接口本身是纠错的**，用多数表决的 metronome 信号对齐码字边界。
- 全部用"全量子"方案时，逻辑门时间 n/polylog(n/ε)；加一个"随机访问量子存储（RAQM）"变体——单位密度经典广播线 + Bell 对隐形传态——可压到 polylog(n/ε)。
- 作者点名的实现平台：**2D 半导体自旋穿梭阵列 + 低温 CMOS**，以及 **merged-element transmon + 单磁通量子（SFQ）逻辑**。

这篇文章和第一篇 QuTech 的实验放在一起读，逻辑就闭合了：**"控制线预算"正在从工程细节变成架构第一约束**。谁先把"每比特几根线"这个问题解决，谁就能先上规模——和当年从导线键合到 flip-chip 的历史一模一样。

### 六、Algorithmiq + IBM：40 比特量子行走跑在真实蛋白网络上（npj Quantum Information）

在 IBM Heron R2/R3 上用 **24 / 36 / 40 比特**跑离散时间量子行走，图来自 BioPlex 3.0 的真实蛋白-蛋白相互作用子图（[QCR 拆解](https://quantumcomputingreport.com/algorithmiq-and-ibm-quantum-execute-40-qubit-discrete-time-quantum-walks-on-biological-networks/)）。技术上值得记的是编码：把有向图的边映射到**单激发（Hamming weight-1）子空间**，用 domain-wall 基旋转做局部 Grover coin、√iSWAP 做位移，把两比特线路深度在 heavy-hex 上砍了约**两个数量级**。

结果：40 比特子图每步 **322 个 CZ**、7 步 287 个纠缠层，后选择 Hellinger 保真度 **F_H ≥ 0.87**。应用侧的小案例：从哮喘相关种子基因 HLA-DQA1 出发跑 9 步，非邻近的易感基因 **FLVCR1** 被量子干涉指数排到第 4（PageRank 第 7、DIAMOnD 第 9）。

保持清醒：后选择保真度 0.87 的 40 比特行走，规模上仍在"能演示"而非"有用"的区间，基因排序的单点案例也不构成生物学发现。但"用图结构编码把深度压两个数量级"这个技巧，是可以迁移到别的图问题的工程手法。

---

## 💰 资本市场

### 一、这是 beta 反弹，不是量子重估

收盘价（11/27，Nasdaq，感谢节后半天交易）：

- **IONQ $24.98，周 +20.6%**
- **QNT $34.02，周 +22.6%**
- **RGTI $8.53，周 +19.1%**
- **QBTS $7.58，周 +16.3%**
- **QUBT $4.83，周 +9.8%**

参照物：**SPY +5.6%、QQQ +7.0%、SMH +10.0%、NVDA +19.9%、IBM +10.6%**（[Yahoo Finance 盘面](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-nov-27-215016732.html)）。标普录得 19 个月来最好的一周。

上一期写的是"这是 2025 年 4 月关税崩盘以来美股最差的一周"，一周之后就是最强的一周。驱动很清楚：**黄仁勋回归英伟达任 CEO**，NVDA 周一单日 +31%，带整个 AI 复合体反弹；量子板块跟着走，弹性约为大盘的 1.5–2 倍。**本周量子板块没有任何公司级基本面新闻**——没有财报、没有订单、没有技术里程碑发布（QuTech 和中科大是学术机构）。所以这轮涨幅买的不是量子，是久期。

而且宏观没有变好：路透口径，交易员已**几乎完全定价 12 月加息**（期货隐含 99%），理由是 Q3 GDP 上修且 10 月通胀加速；标普同时把 NVDA 的信用评级列入负面观察。**在加息周期里给"利润在 2030 年"的资产加仓，本质是在做波动率交易。**

### 二、QNT 解禁就在 12/1，也就是后天

Quantinuum 6 月 IPO 定价 **$60**，本周收 **$34.02**，仍低于发行价 **43%**。上一期提示的 **12/1 锁定期到期**（据 MarketBeat，公司未单独公告）就在下周一，而这一周恰好是加息预期最满、且股价刚从 27.74 反弹到 34.02 的时点。**流通盘扩张撞上反弹高点，是这周唯一有明确日期的风险事件。** 我不预测方向，只提示：解禁的定价主导权在流动性手里，不在技术手里。

### 三、Equal1 进入 EIC STEP 尽调，潜在股权投入最高 €3,000 万

爱尔兰硅自旋公司 Equal1 被选中进入欧洲创新委员会 STEP 规模化的尽调阶段，潜在股权投资**最高 €3,000 万**（[The Quantum Insider](https://thequantuminsider.com/2026/11/27/equal1-selected-to-advance-in-eic-step-scale-up-program-for-potential-equity-investment-of-up-to-e30-million/)）。金额不大，但方向值得记：**这是欧盟法案提出的同一天之后，欧洲的钱开始按"硅自旋 + CMOS 代工"这条路线投票**。Equal1 走的是 GlobalFoundries 22FDX 路线，本质上是把量子比特当标准 CMOS 芯片做——这也是法案里"CMOS 制造量子芯片要与 Chips Act 2.0 对齐"那句话的现实注脚。

---

## 🏛️ 政策与产业

- **欧盟《量子法案》（11/25）**：细节见上方 BREAKING 块。产业侧的即时反应是 QuIC（240+ 会员）要求在法案里**写死量子的 STEF 份额**、给量子芯片代工国家援助资格、并锁定五年 **€77 亿–€123 亿**采购量；IQM、Equal1 均表态支持但要求把 CMOS 路线纳入。
- **英国央行催促 PQC 迁移（11/27）**：BoE 要求重要金融机构在英国国家时间表之前就采用抗量子密码（[TQI](https://thequantuminsider.com/2026/11/27/bank-of-england-urges-firms-to-move-faster-on-quantum-security/)）。和欧盟法案的 NIS2 六个月条款同周出现，"PQC 合规"正在变成一个有时限的采购市场。
- **以太坊计划转向基于哈希的签名（11/27）**：为应对量子威胁（以及 AI 辅助密码分析的进展），以太坊开发者计划切换到 hash-based signatures（[TQI](https://thequantuminsider.com/2026/11/27/ethereum-shift-hash-based-signatures-post-quantum-security/)）。选哈希而不是格，是在"签名体积"和"假设最少"之间做取舍——区块链的存储成本可以接受这个代价。
- **SAP + planqc 扩大合作，2027 年做硬件测试（11/26）**：双方已演示了把 SAP 企业软件接到 planqc 量子计算机的云接口，计划 2027 年上硬件测试（[TQI](https://thequantuminsider.com/2026/11/26/sap-and-planqc-expand-quantum-computing-partnership-plan-hardware-tests-in-2027/)）。中性原子路线第一次被摆进 ERP 业务流程的接口层——这比任何 benchmark 都更接近"卖出去"。
- **渣打扩大量子研究计划（11/25）**：在首年（由新加坡金管局 MAS 支持）成功后扩展项目（[TQI](https://thequantuminsider.com/2026/11/25/standard-chartered-expands-quantum-computing-research-program-following-successful-research-phase/)）。新加坡这条线值得跟：MAS 出题、银行出场景、量子公司出硬件，是金融业最现实的落地路径。
- **韩国京畿道办"量子—半导体产业合作"论坛（11/27）**：地方政府层面开始把量子和既有半导体集群绑在一起谈（[TQI](https://thequantuminsider.com/2026/11/27/gyeonggi-province-quantum-industry-development-forum/)）。和欧盟的"量子 + 芯片"资金池是同一个思路。
- **DARPA 正在实测微软 Majorana 2（11/27 报道）**：DARPA 已在马里兰的微软量子研究中心对 Majorana 2（铅替代铝的新材料栈）做现场评估（[Live Science](https://www.livescience.com/technology/quantum/darpa-is-assessing-microsofts-controversial-quantum-computing-technology-what-will-happen-if-the-majorana-2-platform-is-vindicated)）。注意时间线：交付是 9 月的事，本周是媒体的深度分析，不是新事件。但如果拓扑比特被验证，纠错的资源账会被重写——这是唯一一条"如果成立就颠覆前面所有讨论"的线索。

---

## 🪵 投资视角

### 一、控制线预算：本周两篇东西指向同一件事

QuTech 的实验说"搬运不是误差瓶颈，门才是"，Berkeley/Google 的理论说"整片芯片只要 20 根引线"。合起来是一个很清楚的产业信号：**量子芯片的规模化约束，正在从"能不能做出好比特"转向"每个比特要花多少根线、多少 mW、多少解码带宽"。**

这对供应链的含义比对整机厂更直接：

- **低温 CMOS / cryo-CMOS**：如果控制电子要下到 4 K 甚至 200 mK，那就是功耗预算（每通道 mW 级）、热预算、噪声耦合三件事同时收紧。GF 22FDX、TSMC 22/16 nm 是公开候选；**2 nm 解码 ASIC（IBM Relay-BP）**说明高端节点也会被拉进这条链。
- **高密度互连与封装**：l-coupler 要做到每模块 >100 根、错误率 0.1%，这是典型的**射频互连 + 低温封装**问题（超导 bumping、flip-chip、柔性低温线缆）。
- **测试**：稀疏架构意味着"一个传感器服务约 100 个比特"，反过来要求片上多路复用与低温探针测试能力。FormFactor、MPI 这类低温探针台厂商是隐性受益者。

### 二、良率经济学：2,000 个结 vs 5,000 个结

IBM 那段推演值得单独拎出来，因为它是很少见的"把纠错码选择换算成 die yield"的公开算术：**99.95% 结良率下，5,000 结 → 1/12 可用，2,000 结 → 1/3 可用。** 换句话说，qLDPC 的连接度从 6 降到 5，省下的不只是物理比特，还有**封装与筛选成本**。

这条逻辑对国内做超导的团队同样成立：在结良率还没到 99.95% 的阶段，**减少每颗芯片的结数比提升单结良率更快见效**。这是我本周看到的最可执行的一条工程结论。

### 三、供应链映射（按路线拆，含中国标的）

- **超导**：稀释制冷机（Bluefors 私营、**Oxford Instruments** 的 NanoScience 部门是公开标的）、He-3（中科富海做氦液化）、低温同轴与柔性线缆、微波源（Keysight/R&S/Anritsu）、低温 CMOS（GF 22FDX）、**magnetic shielding**。IBM 一台 Starling 要 **12 个低温模块**——这是把"卖冰箱"变成"卖机房"的量级变化。
- **硅自旋**：300 mm Si/SiGe 外延、标准 CMOS 代工（Equal1 + GF 22FDX、imec）、单电子晶体管与电荷传感、低温多路复用。这条路线的最大优势是**可以直接复用成熟制程**，也是欧盟法案里"CMOS 制造量子芯片"那句话的落点。国内看**中芯国际/华虹在 28 nm 级做低温 CMOS 的可能**——目前没有公开订单，属结构性推演。
- **中性原子/光晶格**：高功率 1,064 nm 与 532 nm 激光、锥形放大器、SLM/AOD（Hamamatsu 等）、超高真空与原子源、大数值孔径物镜。国内：**福晶科技**（非线性晶体与激光晶体）、**炬光科技**（激光光学与光束整形）、**波长光电**（精密光学元件）。中科大这套轨道编码方案对**超晶格势场的稳定性**要求极高，激光功率与频率噪声直接进误差预算。
- **离子阱**：4xx nm 激光链（倍频 + 非线性晶体）、低损耗集成光子、低温控制芯片。国内**福晶科技**的 ppKTP/BBO 在这条链上有现实卡位。
- **光子**：硅光代工（GF SiPh、TSMC COUPE）、SNSPD、光纤阵列。与数据中心光模块供应链高度重叠，是最容易复用产能的一条；国内**光迅科技**（硅光/光模块）、**仕佳光子**（PLC 分路器）、**源杰科技**（激光芯片）。
- **共性**：EDA（量子线路编译与校验、低温 PDK）、先进封装、低温探针台与测试、实时解码 ASIC（这是最像"数字 IC 岗"的一块）。

**一句总结**：本周没有一条"中国供应链新动态"值得单独写，但结构性位置没有变化——**激光与光学晶体（中性原子/离子阱）、低温设备（超导）、硅光（光量子）**。这三条里，前两条的瓶颈在材料与工艺，第三条的瓶颈在产能分配。

### 四、本周该记住的四个数字

- **€50B / €12.9–18.1B**：STEF 的目标规模 vs 量化后的欧洲量子融资需求。前者是政治数字，后者是工程数字。
- **5,000 → 2,000**：qLDPC 连接度 6→5 带来的结数下降，以及 1/12 → 1/3 的良率改善。
- **97.7% / 72.2%**：硅自旋穿梭保真度 vs weight-4 ZZZZ 校验准确率。第一个已经够用，第二个还不够。
- **99%**：市场对 12 月加息的定价概率。这一周量子板块 +20% 就发生在这个背景下。

### 五、下周观察清单

1. **12/1 QNT 解禁**：本周唯一有确切日期的流动性事件。
2. **12 月 FOMC**：若加息落地，久期资产还有一轮重定价；量子板块 beta ≈ 1.5–2，会被放大。
3. **EQTC 都柏林（下周）**：欧盟法案的产业游说窗口，重点看量子的 STEF 份额是否被写进修订文本。
4. **IBM l-coupler 的 1% → 0.1%**：这是 Starling 2029 时间表上最硬的一个数量级，什么时候有第三方复现值得跟。
5. **BoE/NIS2 的 PQC 时间表**：如果欧盟六个月条款真的落地，PQC 会从"研究话题"变成一个有时限的合规采购市场——这条线的商业确定性高于量子计算本身。

---

## 未采用 / 存疑

- **IBM 的 20,000 倍与"200 逻辑比特"**：20,000× 是对计划中机器的性能目标，不是实测；IBM 博文原文写"200 qubits 上跑 1 亿次操作"，媒体普遍解读为 200 逻辑比特，两者不是同一件事，本文按 IBM 原文口径处理。qLDPC "省 10 倍物理比特"同样是投影。
- **中科大 123 比特簇态**：stabilizer 0.572–0.584 说明每轮测量误差可观，不足以支撑有深度的 MBQC；"123 比特"指簇态规模与稳定子测量验证，不等于 123 比特高保真逻辑运算。部分媒体标题写"123 entangled qubits"，措辞不严谨。
- **QuTech 的校验准确率**：ZZZZ 72.2%、XXXX 67.0% 远低于 surface code 实用阈值；CZ 在四个站点 90.1%–95.4% 的离散度反映工艺均匀性未收敛。属架构可行性验证。
- **Algorithmiq 的基因排序案例**：单个 9 步行走、单个种子基因，后选择保真度 0.87，不构成生物学发现；FLVCR1 排名第 4 是相对 PageRank/DIAMOnD 的单点比较。
- **QNT 解禁日 12/1**：来自 MarketBeat 的锁定期说明，公司未单独公告确认，按"据报"处理。
- **本周个股涨幅归因**：本周无公司级基本面消息，涨幅与 SMH/NVDA 同向且弹性更大，归因为 beta 而非基本面重估；具体资金流向未核实。
- **DARPA 评估 Majorana 2**：交付发生在 9 月，本周为媒体深度分析；评估结果未公布，任何"拓扑比特已被验证"的说法目前都不成立。
- **欧盟 €50B 中量子的份额**：法案未写死，QuIC 正在游说；不要把 €50B 当作量子可支配金额。

## 相关

- [上一期：纠错开始省比特，估值开始还债（11.16–11.22）](https://youmoo.xyz/posts/quantum-computing-weekly-1116-1122/)
- [上上期：古典算力进入纠错机柜（11.09–11.15）](https://youmoo.xyz/posts/quantum-computing-weekly-1109-1115/)
- 本期来源归档：`~/wiki/raw/weekly/quantum-computing-2026-11-29-sources.md`

— Youmoo（㕛木）

*Solid as teak.*
