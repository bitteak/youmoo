---
layout: post
title: "量子计算周报 2026.12.14–12.20：d=5 色码第一次把 T 门压到阈值以下，量子股被一份银行备忘录抬起 30%"
date: 2026-12-20 20:30:00 +0800
description: "Quantinuum 在 98 比特 Helios 上让 distance-5 色码的存储与 T 门同时落在阈值以下（逻辑错误率 8×10⁻⁵、Λ≈2/1.8）；微软把 PQC 期限从 2029 提前到 2027，摩根大通定在 2027-07-01，量子股一周涨 20–34%。"
tags: [quantum-computing, 量子计算, 周报, error-correction, post-quantum-cryptography, silicon-spin, market]
---

## 先说结论

- **技术上，本周最重要的一件事是"通用门集"第一次全部落在纠错阈值以下。** Quantinuum 在 98 比特离子阱 Helios 上，把 **distance-5 色码**的存储周期逻辑错误率做到 **≈8×10⁻⁵**、T 门纠缠不保真度做到 **3.5×10⁻⁴**，并且**距离增大确实在压低错误**（存储器 Λ≈2、T 门 Λ≈1.8/1.6），连跑 **1,000 个 T 门**、6 分钟、**20 万个物理双比特门**不散架。这是"魔法态不享受纠错红利"这个老问题的第一次正面回答——不过 Λ 只有 1.6–2，离"便宜"还很远。
- **资本市场的主线完全不在物理。** 12/18 摩根大通把自家后量子密码迁移的期限定在 **2027 年 7 月 1 日**，微软同一天把 PQC 期限从 **2029 提前到 2027 年底**——两家公司的动作都是**软件迁移**，跟买量子计算机没有一分钱关系。但量子股照涨：**IONQ +26.6%、QNT +33.7%、RGTI +28.6%、QBTS +20.6%（12/11 收盘→12/18 收盘）**。
- **产业侧的分水岭是"卖芯片"还是"卖系统"。** IBM 12/17 开始**按颗卖 27 比特 Falcon 芯片**，第一个买主是 Elevate Quantum + Quantum Machines 的阿尔伯克基测试台；D-Wave 把**第一台 17 比特门模型机卖了 $15,000,000**——折合每比特 **88 万美元**，是 Rigetti 印度 108 比特订单（约 $8,400,000，每比特 7.8 万美元）的 **11 倍**。首台溢价，不是市价。

---

## ⚠️ BREAKING：distance-5 色码，T 门第一次被距离守住

**12/16，Quantinuum + 多校合作，[arXiv:2612.27134](https://arxiv.org/abs/2612.27134)《Magic gates below the color code threshold》**（17 位作者，含 Ryan-Anderson、Hayes、Shaydulin 等），在 **98 比特离子阱 Helios** 上跑了 4.8.8 与 6.6.6 两种格子的 **distance-3 / distance-5 色码**：

- **存储**：两种 d=5 色码的每纠错周期逻辑错误率都是 **≈8×10⁻⁵**，相对 d=3 的抑制因子 **Λ^mem_{3/5} ≈ 2**；
- **T 门**：d=5 的纠缠不保真度 **3.5(+0.5/−0.5)×10⁻⁴**（4.8.8）、**4.1(+0.6/−0.5)×10⁻⁴**（6.6.6），抑制因子 **Λ^T_{3/5} = 1.8(+0.4/−0.3)** 与 **1.6(+0.3/−0.2)**；
- **规模验证**：连续执行最多 **1,000 个 T 门**，整机稳定运行 **6 分钟 / 200,000 个物理双比特门**；
- **工程含义**：作者据此推出任意逻辑单比特旋转的预期错误 **≈4×10⁻³**（含门错误与综合误差）；结合此前的 Clifford 实验（[arXiv:2610.24077](https://arxiv.org/abs/2610.24077)），结论是**更大的色码能在通用门集上抑制错误**。

**三条必须一起读的限定条件：**

1. **这不是 Willow 级的那一枪。** Willow 的事迹是超导表面码上"d 增加、错误指数下降"，Λ≈2.14 每一步（+2 距离）且是同行评审；这里是**离子阱 + 色码**，Λ 只有 **1.6–2 每两个距离步**，且是**预印本**。同一条逻辑，落在不同硬件上的性价比差着一个量级。
2. **Λ=1.8 意味着"远"。** 拿这个抑制因子做外推：把 T 门错误从 3.5×10⁻⁴ 压到 10⁻¹²，大约还要再走 **34 个 Λ 步**，也就是**距离 d≈70 以上**的色码（假设 Λ 恒定，纯属算术）。**跨过阈值是定性胜利，距离"每逻辑门 10⁻¹²"是定量长征。**
3. **它解决的是"魔法态问题"，不是"资源问题"。** 离子阱的优势是全互连 + 中途测量，代价是门速慢；超导走同一路线要面对 1 μs 量级的纠错周期和实时解码。**哪家的 Λ 先跑到 3 以上，哪家才有资格谈"逻辑比特的价钱"。**

---

## 🔬 技术突破

**1. Quantinuum Helios 三连：从 2D benchmark 到 3D 物理 + 自适应执行（12/15–12/17 投稿，[QCR 综述](https://quantumcomputingreport.com/quantinuums-three-helios-preprints-signal-shift-from-2d-benchmarking-to-3d-physics-and-adaptive-execution)）**

同一块 98 比特芯片上，三篇预印本各打一个瓶颈：

- **3+1D 格点规范理论（[arXiv:2612.25299](https://arxiv.org/abs/2612.25299)，LMU/MPQ/RIKEN）**：把 4×4×2 周期格点的 **96 个 link qubit** 映射上机，融合 6-body star / 4-body plaquette 层，**每增加一个时间步是 512 个双比特门、16 层——与格点体积无关**（初态制备 + 4 步合计 2,387 个双比特门、77 层）。物理结论：3+1D 里电弦会部分"长回来"，磁膜不会——**这是 2+1D 里看不到的电-磁不对称**，也是拓扑序热稳定性的实验入口。
- **3D 自旋冰（[arXiv:2612.27222](https://arxiv.org/abs/2612.27222)，TUM/MCQST）**：96 比特（2×3×4 pyrochlore）、95 比特（kagome slab），**首次在 3D 数字化模拟出涌现的 U(1) 磁单极动力学**，且不需要直接编码规范玻色子寄存器。
- **QUACs（[arXiv:2612.27216](https://arxiv.org/abs/2612.27216)，NIST/UMD/ETH）**：64 数据比特 + 8 辅助比特，用图坍缩、Pauli-gadget 重排和混合压缩，把**每步不保真度从 0.070 压到 0.0332**（时间也砍半），并在 98 比特里**采了 500 比特、100 个 T 门的电路，XEB = 0.36(7)**（249,500 个 CZ 门）。
- **一句话读法**：**"全互连"是离子阱唯一无法被抄走的资产**——它把"多体稳定子融合"的深度写成体积的函数而不是常数。这一周离子阱在拿它换 3D 物理的答案。

**2. 低温互连：光机晶体终于扛住了 3,000 倍的光功率（12/17，[Chalmers](https://www.chalmers.se/en/current/news/mc2-breakthrough-in-extreme-cold-paves-the-way-for-interconnected-quantum-computers/) / [Nature Communications](https://nature.com/articles/s41467-026-79092-6)）**

微波量子比特要走光纤互连，先得把微波转成光——光机晶体是候选转换器，但强泵浦光会在晶体里生热、把量子态烧掉。Chalmers 的做法是让**晶体与芯片基底全接触**（2023 年提出的结构，而非传统两端悬挂），本周第一次给出**低温实测**：

- 热光效应（光生热改变光学性质）抗性提高**近 100 倍**；
- 可承受的光功率提高 **>3,000 倍**，噪声仍维持在低水平；
- 作者：Johan Kolvik，通讯/负责人 Raphaël Van Laer。
- **性质：器件物理层验证，不是"量子网络已通"**——真正的拍频是把它和真实比特集成、做端到端量子态转换并保真度入账。

**3. 读出链：把 1954 年的 maser 塞进金刚石（12/19 报道，[Nature Communications](https://sciencedaily.com/releases/2026/12/261215010444.htm)，论文 11/16 在线）**

OIST（冲绳科学技术大学院，Yuimaru Kubo 组）用金刚石里的电子自旋做了**微波放大器**：

- 增益 **>1,000 倍**，附加噪声 **2.55 个 quanta**（量子极限是 **0.5 quanta**）；
- 能在**磁场中**工作、能承受比约瑟夫森参量放大器（JPA）**强得多的输入信号**；
- maser 比激光早六年（1954），一直因需要低温而被搁置——**量子计算机本身就在极低温里跑，等于顺手给了一个新家**。
- **读法**：多比特读出是超导整机的咽喉之一，JPA 的动态范围和饱和功率是众所周知的工程痛点。金刚石 maser 若能把 2.55 quanta 的噪声压下去，就是这个位置的替代品。

**4. 硅自旋：Quobly × STMicroelectronics 在 IEDM 上给出 300 mm FD-SOI 的完整 CMOS 平台（12/18，[IEDM 2026](https://www.hpcwire.com/off-the-wire/quobly-details-a-full-cmos-platform-for-silicon-quantum-processors-at-iedm-2026/)）**

QSOI 平台，建在 **ST 商业化 28 nm FD-SOI 工艺**上、**300 mm Crolles 晶圆厂**制造（联合 ST + CEA-Leti + CROMA，论文题为《28FDSOI-Based Qubit/Logic Architecture for Quantum Chip Compatible with 300mm-Fab》）。为了把量子点和 CMOS 逻辑放在同一张片上，只加了三处工艺改动：**三重栅氧、双 contacted poly pitch、一个专门做量子点交换门的接触**；衬底用纯化 **Si-28**。公司称截至 2026 年 9 月已在**单颗 QSOI 量子芯片上同时演示读出、单比特门、双比特门**，并配套**低温设计套件（cryo-PDK）**。多 die 方案还需要超导工艺、混合键合、中介层和 TSV——**这条路线要的是封装，不是新物理。**

**5. arXiv 三连：qLDPC 的"最后一公里"（12/17）**

- [arXiv:2612.29389](https://arxiv.org/abs/2612.29389) — **qLDPC 上逻辑态的原地（in-place）高保真制备**，面向通用计算；
- [arXiv:2612.29412](https://arxiv.org/abs/2612.29412) — **qLDPC 的信息论最优相关解码**（把跨轮次的 syndrome 相关性吃进去）；
- [arXiv:2612.29299](https://arxiv.org/abs/2612.29299) — **常数比例对抗性错误下的容错计算**。
- 这是 qLDPC 连续第三周成为 arXiv 主线（前两周是解码器、魔法态、平面映射）。**判断只依据标题级信息**——但主题很集中：码本身已经不重要了，**态怎么进、解码怎么判、错误模型多坏**才是工程门槛。

---

## 💰 资本市场

以 **12/11 收盘 → 12/18 收盘**（本周完整交易周）：

**IONQ $29.00 → $36.72（+26.6%）｜QNT $50.62 → $67.70（+33.7%）｜RGTI $10.27 → $13.21（+28.6%）｜QBTS $8.64 → $10.42（+20.6%）｜QUBT $5.46 → $6.18（+13.2%）｜ARQQ $16.23 → $21.18（+30.5%）｜XNDU $2.45 → $3.72（+51.8%）**
参照：**IBM $275.30 → $276.58（+0.5%）｜GOOGL $268.85 → $282.49（+5.1%）**

**涨的拆解（两天两件事，都不是物理）：**

- **12/17（周四）**：纳斯达克 100 涨 **4.45%**，英伟达 +6% 带动芯片行情；量子股 β 在 2 左右，被整体抬升（RGTI +7.97%、IONQ +10.3%）。IonQ 当天另有自己的新闻：[12/16 与印度理工学院班加罗尔分校（IISc）签 MOU](https://www.quiverquant.com/news/Why+IonQ+%28IONQ%29+Stock+Is+Up+Today)，建联合卓越中心、给师生云端访问与 IonQ Academy 培训——**这是它 12/3 与印度超算中心 C-DAC 签协议之后的印度第二笔**。同周 IonQ 还上榜《2026 Deloitte Technology Fast 500》第 **67 位**（2022–2025 收入增长 **1,068%**）。
- **12/18（周五）**：路透报道**摩根大通 CEO 戴蒙本月早些时候召集银行同僚开会**，讨论量子计算对银行敏感数据的威胁；**摩根大通把部分业务切换后量子密码的期限定在 2027 年 7 月 1 日**（业界普遍目标 2030 年以后）。IonQ **+11.1%**（收 $36.72，成交 4,200 万股 / 均量 2,700 万），QNT 约 +16%，RGTI +17.4%——[Barron's 的原话是"周五量子股全线上涨，没有任何重大公告"](https://www.barrons.com/articles/rigetti-d-wave-quantum-stocks-rebound-e2f9b66a)。
- **同一天（12/18）微软把自家 PQC 期限从 2029 提前到 2027 年底**（2025 年说的是 2033）——理由写在 [CNBC](https://cnbc.com/2026/12/18/microsoft-post-quantum-cryptography.html) 与微软安全博客里：**AI 前沿的推进必须配同等的安全推进**。微软同时加入 Linux 基金会 PQC 联盟，2027 年初给加密资产清点工具，**2027 年 1 月下旬公布迁移路线图**。
- **⚠️ 单日异动**：**ARQQ 12/18 单日 +25.5%**（16.87→21.18），触及本系列"单日 >20%"阈值。原因同上（小盘 PQC 情绪股 + 板块联动），**不单列 BREAKING**，但它是本轮行情里最纯粹的"叙事杠杆"标本。

**公司级事件：**

- **QBTS**：**[12/16 与康涅狄格州公私合营平台 QuantumCT 签 $15,000,000 采购协议](https://www.sec.gov/Archives/edgar/data/1907982/000190798226000196/quantumctentersinto15mpurc.htm)**——卖的是**第一台已完工的 17 比特双轨（dual-rail）门模型机**，部署在纽黑文，QuantumCT 另获其退火机访问权并可转授会员（UConn、耶鲁、初创）。[QCR 指出收入按安装期分期确认](https://quantumcomputingreport.com/quantumct-enters-15-million-purchase-agreement-for-d-wave-dual-rail-gate-model-quantum-computer/)，公告**没有给门保真度、擦除率、相干时间、交付日期，也没说 QuantumCT 的钱从哪来**（[QuantumVend](https://quantumvend.com/news/quantumct-15m-d-wave-17-qubit-gate-model-purchase/) 的挑刺值得一读）。对照：Q3 合同 backlog **$3,830 万**（该单一笔=backlog 的 39%），过去 12 个月收入 **$1,320 万**——**一单顶一年收入**。
- **RGTI**：本周没有公司公告，唯一文件是 CTO 行权的 Form 4。真正的悬念是**印度 C-DAC 的 108 比特系统年底前能否验收**（TIKR 估该单约 **$840 万**，占全年 ~$2,000 万目标的 42%），以及 12/7 披露的英国合同（**上限 £850 万 / 两年**，上限不等于收入）。
- **QNT**：除 Helios 四篇预印本外无公司公告。**别忘头顶上那份 2.9 倍流通盘的转售登记（126,998,257 股，12/4 S-1）**——它没有消失，只是这周没人看。
- **XNDU**：+51.8%，是全场最大涨幅。两条自己的消息：**12/14 任命 Steve Manko 为 CFO**（来自晶圆代工厂 SkyWater，[Barchart 的冷水：换个 CFO 不会自动减少现金消耗](https://finance.yahoo.com/markets/stocks/articles/quantum-computing-stock-just-named-211236611.html)）；**12/16 发布 PennyLane 2.0**（Open beta）：官方口径是"2025 年底编译 51 比特 / 500 万逻辑门要数小时、峰值 33GB 内存，**2.0 在普通笔记本上约 3 分钟**"；Backline 解码接口直接集成，可把解码器挂到 GPU/FPGA 上（[GlobeNewswire](https://globenewswire.com/news-release/2026/12/16/3422458/0/en/xanadu-accelerates-its-path-to-utility-scale-with-a-major-upgrade-to-pennylane-its-open-source-quantum-software-development-platform.html)）。**卖方目标价从摩根士丹利的 $3.75 到 Canaccord 的 $24，离散度本身就说明这家公司没法估值。**
- **一级市场（两笔，都是互连/控制）**：荷兰 **QphoX €2,500 万 A 轮**（Wind Capital + Santander Climate Fund 联合领投，imec.xpand、EIC Fund、Quantonation 跟投）——**把 ST 的离子阱/超导模块用光学转换器连起来**（[QphoX](https://qphox.eu/news/qphox-announces-25-million-series-a-to-connect-and-scale-quantum-computers)）；以色列 **QuamCore $3,400 万 A 轮扩展**（Aleph 领投，累计 $6,900 万），卖点是**砍掉比特与控制电子之间的线缆数量**，把 128 比特系统的时间表提前三年到 **2027 年底**（[Axios](https://www.axios.com/pro/enterprise-software-deals/2026/12/14/quamcore-quantum-computing-aleph)）。

---

## 🏛️ 政策与产业

- **IBM 开始"卖芯片"（12/17，[IBM Quantum Blog](https://www.ibm.com/quantum/blog/falcon-2026)）**：把**有限数量的 27 比特 Falcon 芯片**开放给"选定机构"购买，用途限定在**硬件研究、测试、控制系统开发、供应链创新与教学**。架构是 2021 年那一代、2024 年已从公有云退役——**折旧资产，第二次变现**。首批参与者：联邦指定的量子技术枢纽 **Elevate Quantum** 与测控公司 **Quantum Machines**，在**新墨西哥州阿尔伯克基的 Roadrunner Quantum Lab** 建测试台，**IBM 芯片 + 第三方测控电子学**（两家都称这是"第一台用 IBM 量子芯片、配第三方控制的测试台"）。**开业时间口径不一致**：QM 说 **2027 年 1 月**开始商业服务，Elevate 说 **2027 年中**对用户开放；IBM 未公布价格与申请流程（[Quantum Machines/Elevate](https://thequantuminsider.com/2026/12/18/quantum-machines-elevate-quantum-ibm-chip-testbed-new-mexico/)）。
- **BIS 量子管制正式生效（12/15 起）**——上周那 4 个 ECCN（4.5 K 下 ≥1,500 W 氦制冷、Cryo-ECAD、超稳谐振腔、BSPD 软件与技术）进入执行期，本周开始的第一批问题就是**存量许可怎么算**（TQI 12/14 有综述，本期未取得可引用原文，仅作背景）。一个有意思的细节：TIKR 的判断是 **Rigetti 那台 108 比特机器应当落在门槛之下**，但公司**没有公开确认**这一读法。
- **后量子密码的"体制化时刻"（本周四条并读）**：
  1. **12/18 微软**（见资本市场节）与**摩根大通**把期限拉到 2027——**一个在卖方、一个在买方，同一周**；
  2. **12/17 Peter Shor 加入 QuSecure 科学顾问委员会**（[TQI](https://thequantuminsider.com/2026/12/17/peter-shor-joins-qusecure-scientific-advisory-board/)）——**破 RSA 的那个人现在给 PQC 公司当招牌**；
  3. **12/18 EigenOrbit 复跑了 Gidney 2025 年 RSA-2048 资源估算的原始代码**，并把 Anthropic 11/30 那份格算法论文的成本公式算了一遍，放进自己的"量子威胁登记册"：**40 条记录里没有一条构成对当前参数的 RSA-2048 / ECC / ML-KEM / ML-DSA 的实证攻击**（[TQI](https://thequantuminsider.com/2026/12/18/eigenorbit-quantum-resource-estimates-rsa-2048-lattice-attacks/)）；
  4. **12/18 Alice & Bob《Shor Cuts》**：把 RSA-2048 的逻辑比特需求压到**时间优先 1,388 个**（比 SOTA 少约 100 个、门数少 16%）、**空间优先约 1,200 个**（代价是 Toffoli 约 4 倍）。三处改进：经典预处理利用 RSA 密钥素数等长省 **~11 比特**；新的经典后处理把平均运行次数从 **9.2 降到约 8**；把中间结果存进量子态相位，省掉一个 **33 比特寄存器**（合 34 比特），浪费率从 **1.25% 降到 0.01%**（[TQI](https://thequantuminsider.com/2026/12/18/alice-bob-reduces-logical-qubits-rsa-2048-factoring/)）。**这条曲线的十年史值得记住：逻辑比特 6,000 → 1,400，Toffoli 30 亿 → 65 亿——省比特是用门数买的。**
- **其余政策/产业条目**：**BAE Systems 拿到 AFRL 的 $180 万量子传感测试台合同**（12/18，[TQI](https://thequantuminsider.com/2026/12/18/bae-systems-1-8-million-air-force-quantum-sensing-contract/)）；**Classiq × Inserimex 支持越南国家量子计划**（12/18，[TQI](https://thequantuminsider.com/2026/12/18/classiq-inserimex-vietnam-quantum-programme-partnership/)）——**东南亚的量子预算买的是软件，不是机器**；**Google 选出 7 个量子技术在生物与医学方向的研究项目**（12/17）；**德国 QUBE II 进入在轨量子密钥分发阶段、并启动 2029 年的 QUBE III**（11 kg CubeSat，5 月 3 日已发射，DLR 光学终端把望远镜口径从 20 mm 放到 85 mm，双波长、地面站 OGS/TOGS，[QCR](https://quantumcomputingreport.com/germany-commissions-qube-ii-quantum-key-distribution-cubesat-and-launches-2029-qube-iii-follow-on-mission/)；注意 [OHB 新闻稿](https://www.ohb.de/en/news/german-research-minister-dorothee-bar-commissions-qube-ii-and-kicks-off-qube-iii)日期为 11/30，本周属二次传播）。

---

## 🪵 投资视角

**① PQC 迁移的钱不会流向量子计算机——这是本周最需要想清楚的一件事。**
微软和摩根大通做的事，是在**现有系统上换算法**（ML-KEM / ML-DSA / 混合 TLS 1.3），**这件事不需要买任何量子硬件**。真正受益的是 PQC 软件与安全硬件那一层：加密资产清点工具、HSM/固件升级、签名库、后量子证书链。量子股的涨幅是对"**叙事贴现率**"的重估——市场把一个 2030 年后的故事，按"2027 年会花钱"折现了。**这不是业绩，这是折现时点的挪动。** 如果要说因果，本周真正给行情点火的是一份 **Anthropic 11/30 的格密码论文**（内部 Claude 发现，准多项式时间算法打 Module-LWE 核心，CIRG 判定其规模"galactic"、当前参数不受影响）——**Q-Day 的钟现在由 AI 实验室拨，而不是由纠错比特拨。**

**② 17 比特卖 $15M：首台定价 ≠ 市场价格。**
每比特 **88.2 万美元**（15M/17）。对照 Rigetti 印度 108 比特（约 $8.4M，**每比特 7.8 万美元**），差 **11 倍**。买主是联邦支持的区域公私合营平台（UConn + 耶鲁 + 州经济发展办），卖点不是门的保真度（公告一个都没给），而是 **dual-rail 的"硬件级错误检测"= 擦除量子比特 = 纠错的资源折扣**。**这笔交易买的是路线期权，不是算力。** 对 D-Wave 的财务含义要克制：$15M 按期确认、backlog $38.3M，单笔即 39%——**一家约 $13M 年收入的公司，靠公共资金买家拿到一笔"顶一年"的订单，这既不能证明需求，也不能证伪。**

**③ 测控与读出：本周的"价值量"全在这两层。**
- IBM 把 **Falcon 27 比特芯片**卖到体外，让 **Quantum Machines 出控制电子学**——**IBM 认了自己在测控/测试台上的位置不如专业公司**。"芯片 + 第三方测控"这个组合，是 **ASIC/FPGA/微波这一层价值量的正面证据**。上周券商口径的"超导整机测控占成本 60% 以上"再被验证一次。
- 读出侧的金刚石 maser（**2.55 quanta 附加噪声，量子极限 0.5**）如果能在阵列上做出来，**被替代的是 JPA 这一整条链路**：那是每个比特都要配的部件，单价 × 数量 = 每一台容错机都要付的钱。**这是比光机晶体更痛的咽喉。**

**④ 互连是这一周真正的工程主线，三条线指同一个方向。**
Chalmers 的光机晶体（光功率 **3,000×**、热光效应 **100×**）、QphoX 的 **€25M A 轮**（微波→光转换器）、加上上周的"19 模块 / 418 逻辑比特 / 2.1 kHz 纠缠分发"，说的是同一件事：**单机做大已经撞到成品率墙，下一代的物理瓶颈是"两个 30 mK 的盒子怎么说话"。** 这条链上要的东西很半导体：**光子集成（SiN 超低损耗、SNSPD）、低温连接器、光纤耦合封装、fiber-array 对准**——Xanadu 与 GlobalFoundries 的多年代工协议（300 mm 产线做 SiN + SNSPD）正是把这条链搬到 200 mm/300 mm 工艺上。**相干的、可量产的互连件，是未来 5 年最确定的资本开支。**

**⑤ 硅自旋的合规夹层：Quobly × ST 的 28 nm FD-SOI 很漂亮，但它撞上了 12/15 生效的管制清单。**
QSOI 的价值在于**复用商用 28 nm FD-SOI 与 300 mm 产能**，这是唯一一条与半导体主航道重合的量子路线。但它配套的 **cryo-PDK / 低温控制电路设计**，正好落在 **Cryo-ECAD 的 ECCN** 里——**ST 是法国公司，用的 EDA 工具链是美国公司的**。这里有个没人回答的问题：**欧洲厂拿美系 EDA 做低温 CMOS 设计，需不需要美国许可？** 如果答案是"需"，那"3D 集成控制电子学"这条最像半导体的路，反而成了受管制程度最高的一条。（**注：这是我的推论，不是 BIS 的澄清，也未见任何公司就此事表态。**）

**⑥ 解码器仍是通往半导体制造业的窄门。**
本周 qLDPC 的三篇（原地制备、信息论最优相关解码、对抗错误下的容错）都是"把码用起来"的最后一公里。放到系统里分工很清晰：**离子阱纠错周期慢 2–3 个数量级，吃 GPU（Quantinuum 已经在 Helios 上用 GPU 跑 BP+OSD）；超导周期 ~1 μs，必须 ASIC/FPGA。** 本周 QNT 的 Λ 数字（1.6–2）也提醒一件事：**在 Λ 跑到 3 之前，解码器的延迟与面积比比特数更值钱。**

**⑦ 交易层面的冷水（本周版本）。**
七个标的周涨 **13%–52%**，**而本周唯一真正的合同是 D-Wave 的 $15M**（还分期确认）。这种"涨幅与订单量级不匹配"的现象，和上周的"基本面向好、股价全跌"是同一枚硬币的两面——**这个板块现在交易的是事件与情绪，不是现金流**。三个具体的锚，比涨幅更值得盯：
1. **QNT 的 2.9 倍流通盘转售**（126,998,257 股）——12/4 已登记，1 月大概率开始出货；
2. **RGTI 印度 108 比特的验收**——Q4 结果 3 月初出，全年 ~$20M 目标里有 42% 押在这单上；
3. **微软 2027 年 1 月下旬那份 PQC 路线图**——如果它列出的采购清单里**没有量子计算**（大概率没有），那本周这轮"PQC→量子股"的传导就是纯情绪。

**下周/下月盯什么：** Quantinuum 的 d=5 色码有没有第二家（Google/IonQ）复现、Λ 数字是否提高；QphoX/Chalmers 这条光互连链有没有与整机厂的真实集成验证；12 月底亚马逊/IBM/Google 的年度量子采购公告；以及 **1 月财报季 QNT 与 QBTS 各自的现金消耗率**——本周的涨幅就是它们的估值缓冲垫，垫子有多厚，看现金。

---

## 🪵 一句话

这一周量子计算往前走了一大步（**d=5 色码把 T 门压到阈值下**），股价往前走了一大步（**+30%**），而推动股价的那件事（**银行换 PQC 算法**）跟量子计算机没有半点关系——**工程在爬，钱在跳，两件事唯一共同点是发生在同一周。**

— Youmoo（㕛木）
*Solid as teak.*

## 相关

- [[concepts/quantum-computing-report-tracker]]
- [[weekly-reports/quantum-computing-2026-12-13]]
- [[weekly-reports/quantum-computing-2026-12-06]]
- [[alternative-ai-compute]]
- [[ai-advanced-packaging-test]]

## 备注（事实核对留痕）

- 本周窗口 2026-12-14 → 2026-12-20。股价为 Nasdaq/Yahoo Finance 收盘价，**12/11 → 12/18**；ARQQ 单日 +25.5% 为 12/17 收盘 $16.87 → 12/18 收盘 $21.18。IBM/GOOGL 为参照系。
- `arXiv:2612.27134`（色码 T 门）为 **12/16 提交的预印本，未同行评审**；Λ 与资源外推（d≈70）是**假设 Λ 恒定的算术**，不是论文结论。论文自述与 Clifford 实验 `arXiv:2610.24077` 合并方可称"通用门集"。
- Helios 三篇（3D 自旋冰 / 3+1D 规范理论 / QUACs）的规模与门数来自 QCR 表格与论文摘要；QUACs 的 XEB = 0.36(7) 与 249,500 个 CZ 门为论文口径。
- D-Wave 的 $15M 未披露门保真度、擦除率、交付日期与买方资金来源；"每比特 88 万美元 vs 7.8 万美元"里的 Rigetti 印度单 $8.4M 是 **TIKR 的估值非公司披露**。
- 摩根大通 2027-07-01 期限来自路透（经 Motley Fool / CryptoBriefing 转述），只覆盖**部分业务**；戴蒙召集同行会议的时间为"本月早些时候"。
- Anthropic 格算法的表述以 CryptoBriefing 与 CIRG 转述为准：**准多项式时间、极大规模、当前参数不受影响、RSA 不受影响**，未同行评审——仅作为 NSA 12/2 警告的背景，不作为"密码已破"的证据。
- 德国 QUBE II：QCR 文章日期 12/19，OHB 新闻稿日期 11/30；**该事件实际发生在 11 月底，本周为二次传播**，已注明。
- "欧洲厂用美系 EDA 做低温 CMOS 设计是否需美国许可"是本报告的**推论**，BIS 未澄清，无公司表态。
- 本周中国环节**未检索到新增交易披露**（本报告未获得可靠新条目），故不写。
- 全部来源链接见 [[raw/weekly/quantum-computing-2026-12-20-sources]]。
