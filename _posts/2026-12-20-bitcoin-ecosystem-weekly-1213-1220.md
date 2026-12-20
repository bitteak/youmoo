---
layout: post
title: "比特币生态周报 2026.12.13 – 12.20：Waystone 删掉了 Tripwire"
date: 2026-12-20 20:30:00 +0800
description: "比特币生态周报 12.13–12.20：Waystone 删 Tripwire 与强制 SHRINCS 备份、禁裸 secp256k1 引争议；LND v0.22.0 与 CLN 26.12 连发安全版本；hashprice 月环比 −27%、德州改输电费；ETF 周流出 $9.02 亿。"
tags: [bitcoin, 比特币, 周报]
---

上周那份设计被喷了一周之后，**方案第一次开始收敛**。12/17 傍晚，Pieter Wuille 在 Delving 以 sipa 的名义贴出修订稿，命名为 **Waystone**：删掉了强制 Tripwire，删掉了「每个输出都必须有 SHRINCS 备份分支」的约定，只留下 BIP-360 的 P2MR 输出类型加三种签名选择（P-521 / SHRINCS / 两者混合），并且**不允许只用 secp256k1**。

反对票随即换了理由：James O'Beirne 说「Disallowing bare secp256k1 is a non-starter for me」，Francis Pouliot 不支持「按现状的 Waystone」。也就是说，争了两周的 Tripwire 已经不争了，剩下的只有一条——**要不要给那些不想换签名方案的人留一条路**。1 月底草案截止之前，这是必须回答的问题。

市场这一周给的是相反的读数：BTC 从 $47,614 跌到 $43,773（12/18 早盘低点），现在 **$46,486**，周 **−2.36%**；ETF 单周再流出 **$9.024 亿**，JPMorgan 的仓位指标跌进「极端看空」，7 日均已实现亏损 **$51.5 亿/天**，是 2016 年有数据以来最高。矿工那边同样难看：hashprice 12 月均值 $21.86/PH/日，比 11 月 **−27%**，矿工日收入回到 2023 年初水准，德州又恰好在这周改了输电费的计价方式。

一句总结：**协议层在往收敛走，市场层在往投降走。**

## 一、BIP 进展：Waystone 把「强制保险」换成「可选保险」

**Waystone 全文要点**（[Bitcoin Magazine](https://bitcoinmagazine.com/news/bitcoin-developers-publish-waystone)、[Optech #436](https://bitcoinops.org/en/newsletters/2026/12/18/)、[Decrypt](https://decrypt.co/385362/bitcoin-developers-drop-tripwire-in-revised-quantum-era-upgrade-plan-dubbed-waystone)）：

- 输出类型仍是 **P2MR**（BIP-360）：币锁在一棵脚本树上，公钥在花费前不公开，脚本规则与 opcode 沿用 Taproot；
- 每把公钥带 1 字节 tag 表示类型，持有人三选一：**P-521**（66 字节公钥、131 字节签名，保留小签名与 BIP32 风格派生，但不抗量子）、**SHRINCS**（BIP-363，安全性只依赖 SHA256，签名 548–5,777 字节）、**两者混合**；
- 每种选择都可以**再挂一把 secp256k1 公钥**（花费时两把都要签），但**没有只用 secp256k1 的选项**；
- 作者明确弃用 ML-DSA 等标准化格方案，理由是「格密码近期的突破」+ 非 hash 路线太年轻；
- `bc1z` 前缀作为「已迁出弱化 secp256k1」的链上标记，好处是**任何人能在链上数出有多少币真的搬了**；
- 仍然走软分叉。

**被删掉的是什么**：原设计（12/7，Poinsot 等十人）把输出分成两类叶子，P-521 叶子将来可被软分叉禁用，并用 Tripwire（任何人用「无人知道私钥的 P-521 公钥」签一次即永久触发）来设定那个预期，钱包被「约定」要给每个输出留 SHRINCS 备份路径。反对意见集中在「强制」二字上；Wuille 本人的论点是**可选 Tripwire 不会被足够广泛地采纳**，Salvatore Ingala 则建议做成「钱包默认启用」。Waystone 的处理是全部拿掉，代价作者自己写清楚了：**这让未来迁到更强密码更难**。

**接下来的分歧点只剩一处**（[Cointelegraph](https://cointelegraph.com/news/bitcoin-developers-controversial-quantum-security-plan-waystone)）：

- 反对方：Dario Anongba 称禁裸 secp256k1「像是让 Tripwire 那种引导的温和小号」；O'Beirne 的 **Hashcover**（12/11 提出，保留 secp256k1）与 Waystone 的差别就这一条，Dario 说如果放开，两者「基本合成一个」；Pouliot 认为攻击发生后再让持有人加固而不必搬币，才是合理设计。
- 支持方：jla「fully support Waystone as proposed」；Wei Tang 提出一个漂亮的折中——**挂一把公开可知私钥的 P-521 公钥，就等价于裸 secp256k1**，所以「禁掉」在工程上只是默认值问题。

**BIP 仓库本周的活**：12/18 合并了一批 P2MR 规范打磨——[#2413](https://github.com/bitcoin/bips/pull/2413) 澄清树哈希与脚本校验、[#2393](https://github.com/bitcoin/bips/pull/2393) 修 CompactSize 边界注释、[#2390](https://github.com/bitcoin/bips/pull/2390) 让测试向量校验在 `python -O` 下仍生效、[#2387](https://github.com/bitcoin/bips/pull/2387) 参考实现修复；开放中的 [#2431](https://github.com/bitcoin/bips/pull/2431) 在讲 tapscript sigops 预算差与 leaf version 0x50，[#2407](https://github.com/bitcoin/bips/pull/2407) 的 BIP-363 SHRINCS 还在改。零碎维护：[#2429](https://github.com/bitcoin/bips/pull/2429) 修 BIP-118（ANYPREVOUT）里的拼写错误 `TapSigHash` → `TapSighash`，[#2389](https://github.com/bitcoin/bips/pull/2389) 重新生成 BIP-375（输入公钥绑定 scriptPubKeys）测试向量，[#2423](https://github.com/bitcoin/bips/pull/2423) 新草案 MSE-1 关掉。

另外值得读的是 [Optech #436](https://bitcoinops.org/en/newsletters/2026/12/18/) 的**年度回顾**：BIP3 在今年 1 月上线替代 BIP2（状态从 9 个砍到 4 个：Draft / Complete / Deployed / Closed），cluster mempool、BIP-322 通用签名、cross-input signature aggregation、Silent Payments、Ark 都是 2026 年的条目。

## 二、Bitcoin Core：RC 期，全是运维面

版本线没有变化：RC 是 12/10 的 **v32.2rc1**（另有 v31.4rc1），stable 仍是 10/28 的 v32.1 / v31.2 / v30.4 与 11/20 的 v31.3 / v30.5（[releases](https://github.com/bitcoin/bitcoin/releases)）。

本周合并的 PR 没有一条碰共识或 mempool policy（[commits](https://github.com/bitcoin/bitcoin/commits/master)）：

- [#37029](https://github.com/bitcoin/bitcoin/pull/37029) 在 merkleblock 里清除过期的匹配索引——SPV / 轻客户端的过滤器状态修复，属于那种「平时看不见、久了会漏」的 bug；
- [#36204](https://github.com/bitcoin/bitcoin/pull/36204) 让 server 断开「连上却永不完成请求」的 HTTP 客户端，典型的慢速占位防护；
- [#37260](https://github.com/bitcoin/bitcoin/pull/37260) Qt 6.8.6、[#37256](https://github.com/bitcoin/bitcoin/pull/37256) 去掉 macOS plist 的 LSArchitecturePriority、[#37277](https://github.com/bitcoin/bitcoin/pull/37277) ConnectBlock 基准改用毫秒；
- 测试侧 [#37206](https://github.com/bitcoin/bitcoin/pull/37206) 覆盖「已失效区块头」的 peer 惩罚。

我的判断：RC 周期内保持这种节奏是正常的，但连续三周没有任何 policy 改动，说明**提案季的注意力全部在 BIP 那边**。

## 三、闪电网络：三家实现在两周内连发安全版本

这周是「版本周」，而且三家都是安全驱动的。

**LND v0.22.0-beta（12/18）**（[release notes](https://github.com/lightningnetwork/lnd/blob/v0.22.0-beta/docs/release-notes/release-notes-0.22.0.md)）：

- **出向 remote signer**：以前是 watch-only 节点去连签名机，现在签名机可以主动连出，watch-only 侧不必再开入站端口（`remotesigner.allowinboundconnection` + `watchonlynode.enable`）；
- **BOLT 12**：原生 SQL 节点升级时会建 `offers` / `bolt12_invoices` 两张表，即使关掉 BOLT12 接收——用 `skipmigrations` 的运维要先手动建表；
- **新通道不再接受 static remote key 承诺类型**，协商要求双方支持 anchor；老通道继续可用；
- onion message 有基于图的寻路；新增**实验性本地声誉子系统**（按 BOLT #1280 打分，默认开启但只记录不影响路由，`--debuglevel=REPM=debug` 可看）；
- 一个真 bug：blinded path 的聚合基础费/费率用 `uint32` 算，**超过约 4,295 msat 或 4,295 ppm 就回绕**，导致发票少报费用、支付永久失败；
- 破坏性变更：移除 `sat_per_byte`（改 `sat_per_vbyte`），WalletKit 的租赁参数从「确认数」换成显式无期限标志。

**Core Lightning v26.12「Unjammable Taproot Channels」（12/15）+ v26.12.1（12/16）**（[v26.12](https://github.com/ElementsProject/lightning/releases/tag/v26.12)、[v26.12.1](https://github.com/ElementsProject/lightning/releases/tag/v26.12.1)）：

- v26.12 是**两个周期合一**——9 月那次为了处理「异常大批量的漏洞报告」而跳过，所以这次安全修复覆盖面很宽：runes 与 clnrest、splicing、dual funding 与 funder 插件、LSPS2 JIT 通道、BOLT12 offers、xpay、onchaind HTLC 结算、connectd、watchtower 惩罚交易；
- 一个值得注意的做法：**修复的测试被暂时扣留**，目的是让别人更难把补丁直接转成 exploit，给节点留升级窗口；
- 功能面：`xpay` 正式成为支付命令（`pay` 将在 v27.03 移除）、askrene 学会从成功支付里记流动性边界与费率、下载改成单架构静态 tarball、`--experimental-simple-close` 与 `--experimental-bwatch` 两个实验开关；
- 26.12.1 修的是一个很难看的 bug：**重启时若已关闭但仍在链上结算的通道留下重复 watch，重复项会被后续花费放大，lightningd 内存/CPU 暴涨并停止应答 RPC**；另有通道卡在 `CHANNELD_AWAITING_LOCKIN` 的路径。26.06.11 / 26.06.12 为旧线回移同一批修复。

**Eclair v0.14.10（12/17）**：安全加固版，「部分问题可被恶意节点利用」，建议升级（上周 0.14.9 修的是「对方广播旧 commitment 用 preimage 拿走 HTLC 价值却无法惩罚」）（[releases](https://github.com/ACINQ/eclair/releases)）。

**网络侧（1ML）**：节点 **5,072**（周 −21）、通道 **18,626**（周 +80）、容量 **2,160.55 BTC**（周 +48.6 BTC / **+2.3%**，约 $1.004 亿），平均通道容量 0.115 BTC、平均通道年龄 728 天（[1ML](https://1ml.com/statistics)）。

判断：容量按 BTC 计价 +2.3%，美元计价几乎持平（$1.006 亿 → $1.004 亿）——这不是新资金进场，是币价跌了之后美元的巧合。真正尴尬的是同一个两周窗口里 **LDK 0.2.9（可被盗资金）、Eclair 0.14.9（可被偷 HTLC）、CLN 26.12（扣测试的批量修复）** 三家全部发安全版本：通道对手的攻击面是所有 L2 的长期税。

## 四、可编程层：数据足迹在涨，Shielded CSV 上了主网做演练

**铭文数据第三周只能靠第三方**：ordinals.com/status 依旧 403。Bitview 的日更账本（截至 12/19，[The Data Ledger](https://bitcoinyears.com/bitcoin-data/)）：

- OP_RETURN 累计 **6.57 GB**、**2.998 亿**个输出；
- 自 2022-12 起 **1.1922 亿笔**交易携带铭文，共付 **7,150 BTC** 手续费；OP_RETURN + 铭文交易合计付费 **18,192 BTC**；
- 近 30 天 带 OP_RETURN 的交易吃掉 **30.0%** 区块空间，占全部交易数 **52.9%**；
- **Runes 占 OP_RETURN 字节 48.7%**，2026 年内 **89.6%**；
- Core 30（2025-10-10）放开转发上限以来，越过旧限的交易只有 93,871 笔（OP_RETURN 交易的 0.07%、字节的 1.67%）。

**Shielded CSV 主网 Demo（12/18–24）**：{ideal}（Liam Eagen、Ying Tong Lai，BitVM 作者 Robin Linus 背书）开了七天演示（[发布页](https://ideal.group/shielded-csv.html)、[规格](https://spec.shieldedcsv.com/)、[TokenPost](https://www.tokenpost.com/news/technology/78850)）。机制不难理解：账户状态与有效性证明放在链下，每个账户每次状态变更只往比特币发一条 **112–121 字节**的 commitment（一笔批量能带上百笔付款），隐私证明走新设计的 **MORPS**（基于 SHA-3 的递归证明，手机端 Pixel 9a 约 1.2 秒、iPhone 17 Safari 3.2 秒）。

必须记住的四个限定：demo 币**没有 BTC 背书**、BTC/闪电提现最早 **12/25** 才可能开启、MORPS **未审计**且自列 7 项未闭合的可靠性义务、钱包仍用经典 64 字节 Schnorr 签 sigil，未来 Argo 桥验证的还是 BN254 Groth16（[quantumcrypto.dev](https://www.quantumcrypto.dev/news/2026-12-19-ideal-shielded-csv-morps-bitcoin-demo/)）。所以这是**能力演示**，不是可用产品。

**BitVM 桥本周无主网新进展**。上周 12/9 Citrea 公布 **Clementine V2**（转 BitVM3 garbled circuits 方向、Groth16 迁到 SP1 zkVM、为后量子比特币留接口），代码已开源、审计中；V1 自 1/27 上线以来是唯一在产的 BitVM2 桥，累计约 210 BTC 量（[Citrea](https://blog.citrea.xyz/introducing-clementine-v2-and-post-quantum-bitcoin-bridges/)）。

判断：30% 的区块空间 + 52.9% 的交易数 与「费率三档全 1 sat/vB」同时存在，只能说明一件事——**写数据的需求是免费搭车型需求**：它不创造手续费市场，只消耗区块空间。反对 OP_RETURN 的人真正的不满也在这里，而不是「数据太多」。

## 五、挖矿：hashprice 月环比 −27%，德州把限电套利堵了一半

**难度与出块**：12/12 下调 7.18% 后难度 **134.67 T**，本周 7 天只出 **949 块**（平均 **10.6 分钟**），下次预估 **−2.91%**（进度 56.8%、剩 871 块，约 12/26–27 调整）（[mempool.space](https://mempool.space/graphs/mining/hashrate-difficulty)）。

**算力**：blockchain.info 日值 **966 EH/s**，7 日前 1,010 EH/s（**−4.3%**），日值 930 EH/s；7 日均估算 951.5 EH/s（12/19，30 日 −5.7%，[Simple Mining](https://www.simplemining.io/hashprice)）。所以「算力离网」这个说法本周不成立——**难度下调是出块慢的机械结果**，不是 79 EH/s 集体关机。

**hashprice 与矿工收入**（[Simple Mining](https://www.simplemining.io/hashprice)、[newsbtc](https://newsbtc.com/bitcoin-news/bitcoin-hashrate-mining-revenue-pressure)）：

- 12/20 现货 **$21.78/PH/日**，30 日 **−24.8%**；
- 12 月 1–20 均值 **$21.86**，11 月 $30.08（**−27%**），月内区间 $19.02–26.56；
- 矿工日收入 7 日均值约 **$2,000 万**，2023 年初以来最低（12/18 单日 $1,673 万，一年最低）；
- HIVE CEO 给了个有用的坐标：当前 hashprice 下**盈亏平衡约 18 J/TH**，其 15 J/TH 机队仍有约 **18% 运行利润率**（[TheStreet](https://finance.yahoo.com/markets/crypto/articles/hive-ceo-says-efficient-machines-201957881.html)）。换句话说，**效率 15–18 J/TH 是这一轮的生死线**。

**德州 PUCT 改了输电费计价（12/17 表决通过）**（[Cointelegraph](https://cointelegraph.com/news/texas-adopts-new-power-grid-fees-bitcoin-miners-ai-data-centers)）：

- 原本按**夏季 4 个峰值时段**的用电量算，改为**全年按月度峰值**算；
- 新增/扩容 ≥**75 MW** 的接入须承担 **15 年**最低月费，且按合同峰值 **≥85%** 计（用不用都收），输配电设施就绪即起算，哪怕还没投产；
- American Bitcoin（Trump 家族背书）、Hut 8、德州区块链协会的意见被驳；PUCT 理由：能临时限电的公司也得分摊供电基建成本。

这条对 Riot 这类「夏季峰值主动关机→下一年省输电费」的模式是直接减分（Riot 2025 年报原话是「substantial savings」）。同一天，Schwab 策略师 Jim Ferraioli 说 2028 年部分矿工可能把重心**切回挖矿**（AI 竞争加剧、芯片进步压缩租金）；Bernstein 7 月口径：矿企已锁定约 **$1,500 亿**、**>7.5 GW** 的多年期 AI 合同（[Cointelegraph](https://cointelegraph.com/interview/bitcoin-mining-comeback-ai-economics-shift-schwab-strategist)）。

**矿池（1 周 950 块）**：Foundry USA **25.2%** / AntPool **20.7%** / F2Pool **13.6%**（前三 59.5%）/ SpiderPool 9.6% / ViaBTC 9.5% / MARA 5.6% / SECPOOL 5.6% / Luxor 4.2% / OCEAN 2.6%（[mempool.space](https://mempool.space/graphs/mining/pools)）。

**卖币**：周评引 Kairos 观察——Nakamoto 四天内从 Kraken 贷款抵押品里移出 **650 BTC**（读作卖出）；PowerCompute 11 月卖 29 BTC（同期挖 9.6 BTC）去置换 600 台机器（+80–85 PH/s、不增电力容量）。另有第三方汇总称 Bitdeer 在 12/18 当周产出 257 BTC 并全部卖出、Keel（原 Bitfarms）清空财库——单一来源，[待核实]。

## 六、市场与机构：ETF 再流出 $9 亿，仓位指标进了「极端」

**价格路径**：12/13 $47,614 → 12/17 $43,998 → 12/18 早盘一度 **$43,773** → 现 **$46,486**，周 **−2.36%**，自低点 **+5.7%**，24h −1.51%，市值 $0.936 万亿（[CoinGecko](https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true)）。

**两个宏观触发同日落地**（[BM](https://bitcoinmagazine.com/markets/bitcoin-price-falls-below-44000-as-micron)）：

- **日本央行 12/18 加息至 1.5%**（7–2 票，年内第三次；1989 年以来首次一年三加，1995 年 4 月以来最高）。日元先弱后强，套息平仓压力回到风险资产；
- **Micron FY26Q1 营收 $636.1 亿**（预期 $621.2 亿）、下季指引约 $680 亿，**股价仍跌**。存储/HBM 的好数字与股价的坏反应同时出现在 BTC 的盘前，这条链条现在很短。

**ETF 再度大额流出**（12/14–18）：一周净流出 **$9.024 亿**（11/30 当周以来最大）——IBIT −$4.332 亿、FBTC −$3.947 亿、GBTC −$1.330 亿；12/18 单日 +$1,255 万结束六连流出；12 月至今 **−$17 亿**（[BigGo](https://finance.biggo.com/news/11a8aacc-fd61-4cb6-a1e9-dcf5511f6282)、[tfTC](https://www.tftc.io/bitcoin-etf-flows)）。Bitcoin.com 周评引 Balchunas：这可能是「经典 Sophomore Slump」（类比 QQQ 2002 与 GLD 2012），并给出 2026 年内净流出 **$93 亿** 的口径（与 The Block 上周 −$66.4 亿不一致，[待核实]）。

**JPMorgan 的仓位读数**：IBIT 空头兴趣创上市新高、看跌/看涨未平仓比 12 月初创纪录、CME 期货仓位自 12 月初的下滑是「有记录以来最陡」、动量指标跌破 −2（历史最低）。同一篇里 Dimon 在闭门会要求 JPMorgan **2027-07-01** 前完成 PQC 迁移（网银、消息、软件更新）；美银称 NSA 的警告把银行业原本 2030 年之后的时间表整体前移了（[BM](https://bitcoinmagazine.com/news/jpmorgan-says-bitcoin-positioning-bearish)）。

**机构读法**：VanEck 说鲸鱼的「买入」其实是**地址迁移而非增持**（[BM](https://bitcoinmagazine.com/news/vaneck-says-bitcoin-whale-buying)）；12/18 四个沉睡地址十多年来首次移动近 **$9,200 万** BTC（[The Block](https://www.theblock.co/news/markets/2026-12-18-four-dormant-bitcoin-addresses-move-nearly-92-million-in-btc-for-the-fir)），另一条 15 年鲸鱼移动 $2,300 万（[Decrypt](https://decrypt.co/385375/bitcoin-whale-moves-23-million-btc-15-years-dormancy)）。CryptoQuant：7 日均已实现亏损 **$51.5 亿/天**，2016 年以来最高；Ki Young Ju 测算本轮新买家多数浮亏——ETF 持有人 −42%、Strategy −39%、交易所用户 −33%、上市矿企每挖一枚亏 27%（[news.bitcoin.com](https://news.bitcoin.com/opinion-and-analysis/to-freeze-or-not-to-freeze-week-in-review/)）。

**政策面**：欧盟第 22 轮对俄制裁 **12/18 生效**，交易禁令首次扩到 7 家俄罗斯加密基础设施公司（矿企 **Bitcluster**、矿场运营商 **GIS Mining**，另含 Intellion Data Systems、Sibmain、Promminer、Tokeon、Sistema Crypto LLC），存量终止交易宽限到 **2027-01-07**；Binance 随后限制与 KuCoin 的交易；SEC staff 向 Equiniti/Bullish 发 no-action letter 放行股份转代币；法国 2027 预算通过、未含稳定币 swap 税；日本执政党提议放宽信托型稳定币的税务申报（[news.bitcoin.com](https://news.bitcoin.com/regulation-and-legal/eu-bans-transactions-with-7-russian-crypto-firms-in-new-sweep/)、[Cointelegraph](https://cointelegraph.com/news/binance-restricts-kucoin-transactions-following-eu-sanctions)、[The Block](https://www.theblock.co/news/regulation/2026-12-18-sec-staff-issues-no-action-letter-letting-equiniti-bullish-convert-sh)、[The Block](https://www.theblock.co/news/regulation/2026-12-18-japan-tax-reporting-trust-type-stablecoins-456092)）。

判断：这轮下跌不是新叙事，是「量子折价 + 日元套息 + 芯片股」的叠加。卖压来自**已有持仓**（已实现亏损创纪录、ETF 连续流出），而「鲸鱼在买」被 VanEck 直接判为地址迁移——**上周那 604,431 BTC 的搬家还在被误读成需求**。周末从 $44.8K 回到 $47.0K 的反弹伴随约 **$3.49 亿**空头被清算，更像杠杆去化。

## 七、安全与工具：钱包厂商的供应商成了新前线

- **Ledger 客户数据再度外泄（12/17，第二个供应商）**：这次是评论服务商 **Yotpo** 被打，泄露姓名、邮箱与订单数据（日期、订单号、产品型号）——足够精确定制「我是 Ledger 客服」。Ledger 已暂停集成、换凭据并上报法国数据监管机构；Yotpo 12/10 首告、12/14 称已控制。设备/助记词/支付数据不涉（[Decrypt](https://decrypt.co/385337/ledger-customer-data-exposed-bitcoin-wallet-yotpo-breach)）。
- **Coinbase 终止 AU10TIX（12/18）**：身份验证供应商 AU10TIX 11/25 检测到未授权访问（称数小时修补），涉及部分 Coinbase 客户数据；Coinbase 称资金、凭据、社保号与银行信息未受影响，已通知并断约（[Decrypt](https://decrypt.co/385389/coinbase-drops-identity-verification-provider-customer-data-breach)）。
- **FBI 警告 TraderTraitor 假公司钓鱼（12/17 公告）**：朝鲜黑客组织自 2026 年 7 月底起运营假区块链公司 **CITA Lab**，在 LinkedIn / 脉脉直接招募区块链与加密公司的 DevOps，用「代码审查测试」诱导 clone 其服务器上的恶意仓库。Chainalysis 称与朝鲜相关盗窃今年约 **$80 亿**（占全网 86%），Decrypt 口径 2026 年加密盗窃总额已破 **$100 亿**（[Decrypt](https://decrypt.co/385371/north-korean-hackers-posed-as-crypto-firm-cita-lab-to-target-devops-staff-fbi)、[Decrypt](https://decrypt.co/385400/crypto-thefts-record-10-billion-2026-north-korea)）。
- **其他**：巴西 Mercado Bitcoin 被盗六周后恢复加密提现（12/17）；Block（XYZ）就 Cash App 违反 BSA 与 DOJ 达成 **$9.64 亿**和解（12/18）（[Decrypt](https://decrypt.co/385319/brazil-mercado-bitcoin-reopens-crypto-withdrawals-six-weeks-after-hack)、[BM](https://bitcoinmagazine.com/news/block-xyz-charged-with-bank-secrecy)）。

判断：把「钱包厂商的外包商」当第二攻击面，是这两周最清楚的教训（Ledger 的 Yotpo、Coinbase 的 AU10TIX，一个是评论系统、一个是身份验证）。而朝鲜猎头钓鱼的目标是**开发者的开发机**而不是私钥——拿到一台开发机，等于拿到一次可签名的凭据，这笔账比偷热钱包更要紧。

## 八、链上数据速览

- 区块高度 **980,921**；周内 **+949 块**，平均 **10.6 分钟**/块。
- mempool **89,163 笔 / 36.8 MvB**，待确认手续费 0.0559 BTC；**费率三档全 1 sat/vB**，区块空间持续过剩。
- 难度 **134.67 T**，下次预估 **−2.91%**（进度 56.8%、剩 871 块，约 12/26–27）。
- 算力 **966 EH/s**（blockchain.info 日值，7 日前 1,010 EH/s，−4.3%）；7 日均估算 951–954 EH/s。
- 闪电网络 **5,072 节点 / 18,626 通道 / 2,160.55 BTC**（约 $1.004 亿，周 +2.3%）。
- 日交易量：blockchain.info 的 `n-transactions` 端点本周 502，**本期缺失**（上周同期 486,655）。

## 结语

三件事值得记住。

第一，**Waystone 是一次「把保险从强制改成可选」的换手**。删掉 Tripwire 和强制 SHRINCS 备份分支，采纳阻力明显下降——代价作者自己承认了：将来真要禁掉 P-521，会难得多。现在唯一没谈拢的是**要不要给只想用 secp256k1 的人留一条路**。有意思的是 Wei Tang 的论证：挂一把公开可知私钥的 P-521 公钥，就等价于裸 secp256k1——那这条争议其实不是工程问题，而是「默认值算不算引导」。1 月底之前，这事必须有个答案。

第二，**矿工这周看到的是成本结构变了，不是价格波动**。hashprice 月环比 −27%、日收入回到 2023 年初、难度还要再降 2.9%，而德州把「限电省输电费」改成「按合同峰值 85% 收 15 年」。在这种环境里，**唯一还能自主选择的变量是 ASIC 效率**：15 J/TH 还有 18% 运行利润率，18 J/TH 就是盈亏线。这比任何减半计价模型都直接。

第三，**市场是矛盾读数**：仓位指标到历史最低、已实现亏损到 2016 年以来最高、ETF 一周再走 $9 亿——同时 $44.8K → $47.0K 的反弹伴着 $3.49 亿空头被清算。这不是需求回归，是杠杆在重新定价。对持有人来说，值得盯的不是下周的价格，而是**1 月底那批 PQ 草案里 secp256k1 的处置**与**ETF 能不能止住「被动配置在换通道」**这两件事。

— Youmoo（㕛木）

*Solid as teak.*
