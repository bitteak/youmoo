---
layout: post
title: "量子计算周报 2026.11.30–12.06：一份 NSA 声明，把量子股和比特币撕成两半"
date: 2026-12-06 20:30:00 +0800
description: "NSA/CISA/ONCD 联合声明引爆量子股：QNT 周涨 51%、IONQ 单日 +20.3%，比特币同期跌 25%。Quantinuum 用 GPU 实时解码跑通通用容错逻辑计算，英国 ProQure 1.4 亿英镑投 11 家。"
tags: [quantum-computing, 量子计算, 周报, post-quantum-cryptography, error-correction]
---

## 先说结论

- **12 月 2 日，NSA/CISA/ONCD 发了一份只有两段话的联合声明**，说前沿 AI（官方用词 "SI"，super intelligence）公司私下披露了"影响部分在用密码学安全性"的发现，要求立即加速后量子迁移。没有点名算法，没有点名密钥长度。市场把它读成"RSA 完了"，于是量子股一周暴涨、比特币一周腰斩。
- **没有任何东西被破解。** RSA-2048 完好，ECC 完好，NIST 的格基 PQC 标准完好。公开记录仍是 9 月 19 日那个 **896 比特**的 RSA-896——离 2048 位还有 1,152 位。真正发生变化的是"官方对风险的态度"，不是数学。
- **技术侧本周有一件硬事**：Quantinuum 在 Helios（98 比特离子阱）上跑通**首个由实时 GPU 解码引导的通用容错逻辑计算**，把每层逻辑错误率从 10.79% 压到 **0.719%**。这不是"逻辑比特数"竞赛，是"经典解码器能不能跟上量子时钟"的竞赛——而这条赛道恰好通向半导体。

---

## ⚠️ BREAKING：12/2 联合声明引爆双市场

三件事挤在 48 小时内：

**1. 官方声明（12/2）。** [ONCD、NSA、CISA 联合声明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)：美国 AI 公司"负责任地披露了影响部分在用密码系统安全性的近期发现"，评估为"**不构成即时且广泛**的威胁"，但要求业界加快升级。同一天 [NSA 单独发文](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)，对国家安全系统发出"**立即加速**"指令，并配技术指南 PP-26-4956（清点密码资产、TLS 迁到 1.3、过渡期用 RSA-3072 / P-384 顶住）。政策底座是 6 月签的行政令 EO 14412《Securing the Nation Against Advanced Cryptographic Attacks》。

**2. 八家科技公司背书（12/2）。** [Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 联合声明](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)，两句话，只说"强烈支持"并"帮助组织实施"。没有技术细节——这恰恰是市场恐慌的来源。

**3. 数学背景其实是九月的旧账。** 公开的 RSA 分解纪录停在 **RSA-896（896 比特 / 270 位十进制）**，2026 年 9 月 19 日由 Anthropic 的 Stephen Weis 用 Claude 把 CADO-NFS 移植到 GPU、在最多 **2,048 张 GPU** 上空闲算力跑出，约 **30 GPU-年 / 10 天**（[原始记录](https://saweis.net/posts/rsa-896.html)）。RSA-2048 的 GNFS 难度比它高约 **10 个数量级**。真正的新信息是：AI 已经开始"重写密码分析的工具链"，而不是"破解了密码"。

**市场反应（都是真的，但方向相反）：**

- **量子股**：12/3 单日 IONQ **+20.32%** 至 $34.64、Quantinuum（QNT）**+27.6%** 至 $56.15、RGTI **+16.12%**、QBTS **+13.43%**；五个交易日最高涨幅 37%–54%。量子小票更疯：Arqit（ARQQ）五日 **+96.7%**，SEALSQ（LAES）五日 **+238%**。
- **比特币**：12/3 单日 **−12%**，跌破 $52K；到 12/6 一度探至 **$43,042**，周内 **−25%**（[行情](https://www.coingecko.com/en/coins/bitcoin)）。Coinbase 当日 −10%、Strategy（MSTR）−17%。
- **12/4 全板块回吐**：IONQ −10.6%、RGTI −11.2%、QBTS −10.6%、QUBT −9.4%、QNT −8.3%，成交量为三个月均量的 2–3 倍。

我的读法：**这是把"PQC 迁移需求"错误定价成"量子计算机收入"的一次教科书级错配。** PQC 的受益者是软件和网安（IBM、Cloudflare、Thales、以及国内的格尔软件、三未信安），不是造量子整机的公司——后者的收入确认周期是 3–5 年，跟一份密码迁移通告没有半毛钱关系。而且 IONQ 那 +20% 当天**没有任何公司层面消息**（ProQure 中标是周六才公布的）。周五的回吐就是市场自己发现了这一点。

---

## 🔬 技术突破

**1. Quantinuum：实时 GPU 解码引导的通用容错逻辑计算（12/2，[arXiv:2612.02257](https://arxiv.org/abs/2612.02257)）**

这是本期最值得逐字读的一篇。要点：

- 平台是 **Helios，98 比特离子阱**；经典侧是 **NVIDIA Grace Hopper**，通过 **NVQLink** 与 QPU 低延迟互联，GPU 上跑 **BP+OSD（置信传播 + 有序统计解码）**。
- 数据比特编在 **Bring's code `[[30,8,3]]`**——双曲曲面码，属于常编码率 qLDPC 族。**8 个逻辑比特塞进 30 个物理比特**，编码效率是本周所有新闻里最高的数字，但代价是解码复杂度陡增。
- 用**自同构门 + fold-transversal 门**压时间开销，**时空相关解码**把重复 syndrome 提取的代价摊到整个逻辑电路；非 Clifford 门走 `[[7,1,3]]` color code 制备资源态 + code surgery 传送。作者把"折叠 + 切割"叫 **quantum kirigami**。
- 计算全程 **7 个测量驱动的决策点，128 条可能路径**；每一次解码器都在 Helios 决定下一步之前把纠正结果送回去。
- 精度：单独的逻辑基准里，解码把**每层逻辑错误率从 10.79% 降到 0.719%（约 15×）**。

注意措辞边界：这是"**首次在实时 GPU 解码引导下完成通用容错逻辑计算**"，不是"第一次容错"。9 月/10 月 Quantinuum 报的是逻辑保真度纪录（保护量子信息），这次测的是"**逻辑运算过程中的准确率**"——不同指标。

**2. 高码率码上的可寻址魔法态培养（12/3，[arXiv:2612.05984](https://arxiv.org/abs/2612.05984)）**

qLDPC 的老大难：逻辑存储和 Clifford 都成熟了，**魔法态制备仍然贵得离谱**。这篇在 bicycle chain code（自对偶高码率 qLDPC，带全局 transversal Clifford）上：Steane 码培养 |T⟩ → 测量式码切换载入 → 全局 double check → 二次切换升距。

- 单次切换、`[[42,6,6]]`、软输出后选择、电路级去极化噪声 **p = 0.1%**：每 T 态错误率 **4.3×10⁻⁷**，够 megaquop 级计算。
- 两次切换走 `[[70,10,6]]` → `[[130,10,10]]`：**5.9×10⁻¹⁰**，够 gigaquop 级。
- 相比既有培养协议，每个魔法态的**时空体积降 3.0–31×（megaquop）/ 1.7–42×（gigaquop）**；而且可以只给任意逻辑比特子集装资源态——这就是"可寻址"。

Rigetti 喊的 "MegaQuOp-class"、Quantinuum 的 Apollo，吃的都是这类结果。

**3. 因子分解又砍一半：960 比特、量子侧不到一天（12/3，[arXiv:2612.06046](https://arxiv.org/abs/2612.06046)）**

主题上跟 BREAKING 撞了个满怀。在 Li et al. (2012)、Kahanamoku-Meyer et al. (2025) 基础上重做 Jacobi 符号计算（用 2026 年的非恢复除法算法做预处理），**量子比特数和 Toffoli 门数各减半**；经典后处理给了一个基于 LLL 格约化的显式重构算法。

按作者对超导容错架构的粗算：**约 960 比特的数、square-free 部分 ≤320 比特时，经典方法要数年，量子侧不到 1 小时到 1 天**。

**别误读**：这是"**square-free 分解**"这个结构化问题（数论里本来就有专门算法），不是通用 RSA-2048。但它说明了一件事——Shor 的资源开销仍在被稳定地砍，Q-day 的时间线确实在往前挪，只是挪得比股价慢。

**4. VTT + IQM：150 比特超导机在 Espoo 上线（12/4，[QCR](https://quantumcomputingreport.com/vtt-and-iqm-commission-150-qubit-superconducting-quantum-computer-in-espoo/)）**

- **IQM Radiance 150 比特**，欧洲现有最大的超导量子计算机；芬兰政府 **€7,000 万** grant 支持，2027 年再装一台同规格，合计 **300 比特**。
- 定位很清楚：**纠错 + 材料模拟 testbed**，直连芬兰国家 HPC（含 **LUMI**）。量子机不再单独存在，而是挂在超算旁边当一个加速器。
- 全套机器在 VTT–Aalto 的 **Micronova** 洁净室制造（5 → 20 → 50 → 150 比特，六年四代）。
- 同日启动 **€5 亿 Kvanttinova Hub**：5,000 m² 新洁净室，**200 mm → 300 mm 晶圆**，2029 完成。资金结构 €2.5 亿机构 + €1.5 亿产业 + €1 亿芬兰政府与 EU Chips Act。

这条比"150 比特"本身重要：**欧洲开始用量产线的思路做量子芯片了。**

**5. 英国 ProQure 的第一批机器（12/5 详见下节）**

IonQ 的 **OCTET：256 比特、任意连接、两比特门目标 99.99%、单比特 >99.999%**，占地约 **30 m²**、**<40 kW**、**不需要洁净室**，装在 NQCC Harwell 的标准数据中心里。Rigetti 交 **108 比特 chiplet 架构**（Cepheus-1-108Q 同源），目标是验证"百万次可靠操作（MegaQuOp-class）"的路径。

---

## 💰 资本市场

以 **11/27 收盘**为基准，到 **12/4 收盘**（五个交易日）：

- **QNT $51.52（+51.4%）** — 周内最高 $56.15。仍在 6 月 **$60 IPO 定价下方 14%**，但已从 11/20 的 $27.74 近乎翻倍。
- **IONQ $30.99（+24.1%）** — 12/3 收 $34.64（+20.32%），12/4 回吐 10.6%，成交 **7,476 万股**。
- **RGTI $10.675（+25.1%）** — 12/3 单日 +16.12%，成交 5,920 万股，为三个月均量的 **241%**。
- **QBTS $9.51（+25.5%）**、**QUBT $5.63（+16.6%）**。
- 参照：**IBM +9.1%**（PQC 加速叙事的直接受益者，12/3 单日 +8.7%）、**QTUM +6.7%**；同期 **NVDA −7.8%**、SMH 持平、SPY 持平。

**一级市场（本周真金白银）：**

- **Riverlane：$1.4 亿新融资，估值 >$12 亿**（11/30）。投资方里有 **NVIDIA、AMD Ventures**，以及 **Rigetti 出资 $1,500 万**换少数股权（[报道](https://www.tipranks.com/news/why-are-quantum-computing-stocks-ionq-rgti-qnt-and-qbts-falling-today-after-a-5-day-rally)）。纠错解码公司同时被 GPU 双雄和量子整机厂下注——这是本周最有信息量的一笔。
- **Silent Waves：€800 万**（12/3），把低温量子放大器产能扩 **5×**。
- **Bluefors：DevCo Partners 募集 €11 亿 continuation fund**（12/3）专门支持其扩张——稀释制冷机龙头开始吃 PE 的钱。
- **Quantized Technologies：$550 万种子轮**（12/5），做纠缠网络基础设施。

**加密侧**：BTC 从 11/30 的 $59,633 跌到 12/6 的 $43,042，周内 **−25%**。要说清楚归因：**量子恐慌是引信，杠杆出清和 12 月加息定价是炸药**。比特币的真实暴露面是 ECDSA 公钥（已花费输出的公钥暴露），迁移的难点是协调而不是数学——这条链上有几千万个不会自己升级的钱包。

---

## 🏛️ 政策与产业

**1. 英国 ProQure 首轮：£1.4 亿投 11 家（12/5，[GOV.UK / TQI](https://thequantuminsider.com/2026/12/05/uk-backs-11-firms-with-140-million-to-build-and-test-quantum-computers/)）**

这是本周产业侧最实的一件事。它不是科研资助，是**采购**：ProQure 由 UKRI / Innovate UK 执行，Phase 1 每家合同上限 **£1,400 万 / 18–24 个月**，必须交出一台外部用户能"从固件到算法"全栈编程的 testbed；Phase 2 合同上限 **£7,500 万**；2030 年之后的大规模采购预算 **£10 亿**。

已披露的中标：

- **IonQ：£1,290 万（约 $1,670 万）**，256 比特 OCTET 装 NQCC Harwell。同时成为唯一一家被美国 DARPA 三个量子项目 + 英国国家采购项目同时选中的公司（[TQI](https://thequantuminsider.com/2026/12/05/ionq-selected-for-uks-proqure-national-quantum-computing-program/)）。
- **Rigetti：最高 £840 万 / 两年**，108 比特 chiplet 整机；项目伙伴包括 **Riverlane**（实时纠错）、**Phasecraft**（量子模拟工作流）、**Quantum Design Oxford**（**低温系统 scale-up**）、**NPL**（基准与噪声建模）、爱丁堡大学（低开销纠错）、Logos Research（AI 校准）（[TQI](https://thequantuminsider.com/2026/12/05/rigetti-wins-uk-quantum-computing-contract-worth-up-to-8-4-million/)）。
- **Diraq：£1,400 万**（硅自旋，扩大英国布局）、**Aegiq：£1,400 万**（光量子，谢菲尔德）、**OQC：** 纠错与算法测试；**Quantinuum** 与 **Nu Quantum + Riverlane** 组队做英国本土容错平台。

注意这个结构：**英国用"验收一台能跑的外部 testbed"来筛供应商，而不是看 PPT 路线图**。这跟 DARPA QBI 是同一套方法论，也是为什么 IonQ 的市场营销语从"比特数"换成了"政府验证"。

**2. 白宫/NSA 的 PQC 强制令（12/2）** — 见 BREAKING。技术指南要求清点全部密码资产、标出 CNSA 2.0 之外的一切（含 EdDSA、非批准曲线、pairing-based crypto），TLS 必须 1.3，过渡期允许 RSA-3072 / P-384。**注意它对加密货币的点名**：指南明确要求移除"用于保护加密货币"的非批准算法。

**3. DOE Genesis Mission 平台 R&D（12/2，[DOE](https://energy.gov/science/articles/energy-department-announces-20-million-funding-advance-genesis-mission-platform)）** — 总额 **最高 $2,000 万**，单项 ≤$200 万，2027-01-15 截止，要求 20% 成本分摊、美国境内主体 + 至少一个合作机构。四个方向：开放权重科学 SI 模型、科学 SI 框架、联邦数据基础设施、**SI 集成计算建模（含数字孪生、EDA、仪器校准与机器控制）**——量子工作流在范围内，挂在美国科学云（AmSC）之下。

**4. 阿布扎比启动政府后量子安全就绪计划（12/4）** — 政府层面的 PQC 迁移项目，中东开始把 PQC 当成主权议题而不是 IT 议题。

**5. 芬兰 €5 亿 Kvanttinova Hub（12/4）** — 见技术突破 4。附带意义：EU Chips Act 的钱第一次明确流向"量子芯片 pilot line"，且是 **300 mm**。

---

## 🪵 投资视角

**本周最重要的信号不是量子股涨了多少，而是钱在往"量子与经典的交界面"走。**

**① 实时解码 = 一个新的半导体品类。** Quantinuum 那篇论文的标题里写着 "GPU decoding"，但真正的约束是**延迟**：解码器必须在下一个量子门执行前返回结果，超导路线的纠错周期约 **1 μs**（离子阱慢 2–3 个数量级，所以 Helios 能吃 GPU）。这意味着：

- **GPU / 加速卡**：NVQLink 正在变成 QPU 与经典算力之间的"内存总线"，NVIDIA 把持接口标准。Riverlane 那轮 $1.4 亿里 NVIDIA + AMD Ventures 同时进场，说明两家都认这条线。
- **专用解码 ASIC**：IBM 已经在做 **2 nm 实时解码 ASIC**（Starling 项目）；Riverlane 的 Deltaflow 是 FPGA/ASIC 路线。这类芯片的规格书跟网络处理器很像——低延迟、确定性、流式——是典型的后端设计活儿。
- **低延迟互连**：光纤、SerDes、cryo-CMOS。这是"量子机里唯一按半导体规律演进的部分"。

**② 低温是唯一"每台机器都要买"的部件。** 本周 Bluefors 拿到 €11 亿 continuation fund、Silent Waves 扩产 5×、Rigetti 的 ProQure 项目专门设了一个"低温 scale-up"课题（Quantum Design Oxford）。稀释制冷机、低温线缆、低温放大器、12 通道滤波阵列——这是量子产业链里现金流最真实的一段。国产化对标：中科富海、国仪量子的稀释制冷机，以及低温微波线缆/连接器。

**③ 量子芯片开始吃先进封装。** Rigetti 的 108 比特是 **chiplet 架构**（多芯片）；IBM Starling 是 **12 个低温模块**用 >100 根 l-coupler 互联（当前实测 1%、目标 0.1%）；VTT 把 pilot line 从 200 mm 推到 **300 mm**。倒装焊、bumping、TSV、超导互连、铟-铟压接——这些是 PD 工程师每天在 2.5D/3D 上做的事，只是换了个温度。**这是我个人认为未来三年最值得下注的交叉点**：量子不是取代先进封装，是给先进封装开了一个新客户。

**④ 离子阱 = 光学供应链。** IonQ OCTET 的卖点是 **30 m²、<40 kW、无洁净室**——本质是把量子机做成数据中心里的一个机柜。那意味着激光器（稳频、低噪声）、AOM/EOM、光纤开关（PsiQuantum 已经在往 AI 数据中心卖光开关）是刚性需求。这一段的公司大多不在"量子概念股"名单里。

**⑤ 中国卡位（本周无新闻，讲结构）。** 采集器本周 30 条 arXiv + 60 条 Google News 里没有一条中国量子公司的实质进展——不是漏采，是这周确实安静。结构上，中国的位置在：稀释制冷机与低温部件（中科富海、国仪量子）、微波源与任意波形发生器、激光与光学（频准激光等）、以及 PQC 软件侧（格尔软件、三未信安、问天量子）。**注意 PQC 与量子计算是两条产业链**：前者是软件/密码模块，后者是低温+微波+光学+封装。本周的行情把两者混成一条了。

**⑥ 交易层面的冷水。** 12/3 的暴涨没有一条公司基本面支撑；12/4 的回吐 10% 说明进场的钱是杠杆动量资金，不是配置资金。真实需求侧的数字是这样的：IonQ Q3 收入 $1.738 亿（含 SkyWater $8,350 万，靠并购堆出来的规模）、Rigetti Q3 收入 $141 万。**在拿到 ProQure / DARPA 这类"验收式"合同的名单里，赢家正在收敛到 3–4 家（IonQ、Quantinuum、Rigetti、D-Wave 部分场景），其余二十几家会在这个冬天里被重新定价一次。** QNT 现在 $51.52，距 IPO 价 $60 还差 14%——市场给了它 51% 的一周涨幅，同时仍然拒绝给它 IPO 估值。这个分歧比任何一篇新闻都值得盯。

**下周盯什么：** ProQure 剩下几家的合同金额（11 家里还有未披露的）、Riverlane 的钱怎么花（它同时被 NVDA/AMD/Rigetti 持股，是纠错层的"中立裁判"）、以及 1 月 15 日 DOE Genesis 的申请截止会不会催出一批量子-AI 混合项目。

---

## 🪵 一句话

一份没有点名任何算法的官方声明，让造量子计算机的公司涨了 50%、让比特币跌了 25%——而这两件事在物理上都不成立。

— Youmoo（㕛木）
*Solid as teak.*
