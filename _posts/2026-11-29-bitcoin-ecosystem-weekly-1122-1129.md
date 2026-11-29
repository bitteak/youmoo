---
layout: post
title: "比特币生态周报 2026.11.22 – 11.29：脚本原语的安静一周，矿工的难看一周"
date: 2026-11-29 20:30:00 +0800
description: "比特币周报 2026.11.22–11.29：Tapleaf 0xc2 一次补三个脚本草案（OP_TX/扩展原语/可复用宏），Signet 转 Deployed，Core 孤儿 DoS 机理披露，难度预估 −7.2%、算力 905 EH/s，BTC $59,054，11 月 ETF 流出 $53.9 亿创纪录。"
tags: [bitcoin, 比特币, 周报]
---

这一周比特币没有发生任何共识级的事。没有软分叉激活，没有新的 Testnet，没有 Core 版本发布。如果你只看价格，$59,054、周线 −1.8%，横在 $59–61K 之间，像一条没有心电图起伏的直线。

但把三个坐标系叠起来看，这一周其实很吵：**脚本原语层在动**（BIP-440/441 之上一次补了三个草案，包括第一次进入 BIP 仓库的「宏」）、**矿工的两端在同时收窄**（难度预估 −7.2%，费率三档全贴 1 sat/vB）、**资金面完成了一次历史记账**（11 月 ETF 净流出 $53.9 亿，史上最高）。价格没动，是因为这三股力量互相抵消；不是因为什么都没发生。

## 一、BIP 进展：宏（macro）第一次进入 BIP 仓库

本周协议层唯一有重量的事，是 PR [#2360](https://github.com/bitcoin/bips/pull/2360) 在 11/22 开了三份草案，都建在 **BIP-440**（Varops budget 运行时约束）和 **BIP-441**（恢复被禁用的 Tapleaf `0xC2`）之上——两位作者都是 Rusty Russell 与 Julian Moik：

- **OP_TX**：交易自省，让脚本能读到正在验证的这笔交易的结构；
- **扩展原语**：`OP_CHECKSIGFROMSTACK`、`OP_TWEAKADD`、`OP_BYTEREV`——签名验证、密钥偏移、字节序处理这三个 covenant 里最常被复用的动作；
- **可复用宏**：`OP_MACRO` / `OP_CALLMACRO`。

前两条是熟面孔，第三条不是。**这是「宏」这一原语形态第一次进入 BIP 仓库。** 它的意义不在新增了什么能力，而在把能力**打包**——如果验证逻辑可以封成宏、由脚本调用，那么「每加一个 covenant 需求就往共识里塞一条 opcode」的老路就不是唯一选项，脚本开始像一门能写库的语言，而不是一堆汇编助记符。

从工程口味上说，我更喜欢这条路：它不要求一次性决定「CTV 到底要不要」，也就不必先打赢 2023 年以来那场 BIP-119 的政治战。**绕开僵局，往往比赢下僵局更有效。** 代价是阅读门槛——宏的展开、gas 计量（varops budget 正是为此而生）、静态分析都会更难；这也解释了为什么 BIP-441 要先恢复那条被禁用的 `0xC2`。

状态类动作三件：

- **BIP-325（Signet）Draft → Deployed**，PR [#2364](https://github.com/bitcoin/bips/pull/2364) 11/25 合并。Signet 自 2020 年起就是测试网的事实标准，这次只是账面上的追认，但对下半年 Testnet 4/5 的路线图是个收口。
- **BIP-54（Consensus Cleanup）补上「rule-out forward block」脚注**，PR [#2344](https://github.com/bitcoin/bips/pull/2344) 11/23 合并，把「前向区块引用」明示排除在清理范围外。正文状态仍是 Specification-Complete、未激活。
- **BIP-389 / 394 / 461 的 status→Deployed PR** 在 11/25 同时开出（[#2362](https://github.com/bitcoin/bips/pull/2362) / [#2363](https://github.com/bitcoin/bips/pull/2363) / [#2365](https://github.com/bitcoin/bips/pull/2365)），配套 [Core #36957](https://github.com/bitcoin/bitcoin/pull/36957) 把 389（multipath descriptors）与 394（`rawtr()`）写进 `bips.md`。本周无新 BIP 编号分配。

还有一件不算技术但影响所有技术的事：**BIP 编辑团队要换血**。Mark "Murch" Erhardt 在 Bitcoin-Dev 邮件列表重提 4 月的扩编方案——两个选项，加活跃编辑，或者降低标准只查格式，他明确倾向前者（3 名常态编辑、都能稳定产出），并允许志愿者只服务 12–24 个月。现任编辑 Olaoluwa Osuntokun 表示年底卸任，邮递列表上已有数人报名（[Optech #433](https://bitcoinops.org/en/newsletters/2026/11/27/)）。

这是 8 月 BIP-110 事件之后，编辑治理的第二次公开压力。BIP 仓库是比特币唯一的「规范入口」，入口堵了，所有提案的时间表都会跟着漂。

## 二、Bitcoin Core：无新版本，但把上周那个 CVE 讲清楚了

Core 本周**没有新的 release 或 RC**，stable 线仍是 32.1；11/20 的 **31.3 / 30.5** 是安全维护版（[releases](https://github.com/bitcoin/bitcoin/releases)）。

上周周报只写了「30.5/31.3 修了一个中危 DoS」，本周 [Optech #433](https://bitcoinops.org/en/newsletters/2026/11/27/) 给出了完整的机理，值得单独讲，因为这是个典型的**去重缺失**型漏洞：

自 29.0 起，节点会存「父级还没见过」的交易（孤儿）。每当对等体公告一个孤儿的 wtxid，节点就把该孤儿**全部父级**过一遍 mempool 和近期过滤器——而一条 `inv` 消息最多能塞 50,000 条公告，且**重复项不跳过**。于是攻击者可以：先发一个带数千个缺失父级的孤儿，再发重复它 wtxid 五万次的 `inv`。每条这样的消息能让节点停顿十余秒，期间不处理任何对等体消息，**包括区块**。

修复是 [#35878](https://github.com/bitcoin/bitcoin/pull/35878)：每条 `inv` 内每个 tx 只处理一次。漏洞 7 月由 Project Loupe 发现、安全披露给 Greg Sanders，8 月 stutxo 独立复现；因为被评为「易发现」，advisory 与 30.5/31.3 同日发布。29.x 已 EOL，不再修。

这条漏洞的教训不在代码，在分类：**「停顿十余秒」不是可用性问题，是共识参与权问题。** 一个被别人按着脖子十秒的节点，在这段时间里对链的视图是陈旧的。

本周合并的其余 PR 都是「减负」性质，没有共识变更：

- [#36895](https://github.com/bitcoin/bitcoin/pull/36895) 让 `CScriptWitness` 以**序列化形式**保存 witness 栈，直接省掉 witness 校验路径上的重复内存（release note 已写 reduced memory usage of witnesses）。这是验证者硬件成本的真实下降。
- [#34193](https://github.com/bitcoin/bitcoin/pull/34193) 让 legacy wallet 迁移对失败更健壮——迁移是过去两年最多的资金事故来源，robustness 比新功能值钱。
- [#36716](https://github.com/bitcoin/bitcoin/pull/36716) 连接期只监听 select 的异常集；[#36818](https://github.com/bitcoin/bitcoin/pull/36818) 从 makeseeds 源剔除 `21.ninja`；[#36967](https://github.com/bitcoin/bitcoin/pull/36967) 加版权头 linter；[#37000](https://github.com/bitcoin/bitcoin/pull/37000) 更新 asmap-data 的 GitHub org（仓库迁移的余波）；[#36958](https://github.com/bitcoin/bitcoin/pull/36958) / [#36982](https://github.com/bitcoin/bitcoin/pull/36982) 把 `combine_logs.py` 的 jinja2 依赖和 `--html` 选项拿掉、并支持 mainnet 日志。

## 三、闪电网络：节点在退、通道在长

1ML 本期：**5,085 节点**（周 −7）、**18,681 通道**（周 **+171**），24h 新增通道 212 但新增节点仅 2、更新通道 14,875（[1ML](https://1ml.com/statistics)）。

这组数字的形状比数字本身重要：**存量节点在重新分配流动性，新入场者几乎为零。** 通道数在涨而节点数在跌，说明同一批运营者在开更多通道、把仓位集中；这不是增长曲线，是整合曲线。

需要说明一个数据缺口：1ML 的容量字段本期又抓错了，解析落到 "Nodes Observed"（64,977）。11/08 那期已经踩过一次同样的坑，本期不引用容量，只报节点与通道——**宁可缺一项，也不报一个假数字。**

安全侧，**CLN 的 channel_id 碰撞 DoS 本周才公开**（Nishant Bansal，Delving Bitcoin）。受影响版本 **0.12.0 – 26.06.7**：

攻击者用另一条通道的 funding outpoint 开新通道。`channel_id` 由 outpoint 派生（BOLT2），于是两条通道 ID 相同；CLN 的 `connectd` 按 `channel_id` 把消息路由到每个通道专属的 `channeld` 子进程，这个设计默认 channel_id 唯一——碰撞一出现，断言失败，整节点崩。两个变体：重连时崩（smite 快照模糊测试发现）、关通道时崩（Eugene Siegel 发现）。后一个变体在 ≥25.05 上更狠：两条通道都在数据库里，**每次重启必崩**，直到升级。

不能直接拿走资金，但一条被反复打崩的通道，其资金在「对手方能否按时结算」这件事上有风险。修复在 **26.06.8**，本周才披露细节。

把 Core 那条漏洞和 CLN 这条并排放，会看到一个共同点：**问题都出在「对等体的重复消息没有上限、没有去重」。** 这类 bug 在 2026 年仍然是 P2P 软件最稳定的缺陷来源。

## 四、Ordinals / Runes / BitVM：绝对量在长，经济意义在退

writteninbitcoin 用自建 ord 索引（截至块 976,378 / 11-18）给出：**128,381,965 条铭文、39.8 GB**，占链上「写入」数据的 **84.3%**；Runes **227,505,286 条记录、2.9 GB**（6.13%）（[writteninbitcoin](https://writteninbitcoin.com/en/in-numbers)）。

ordinals.com 本周仍是 403（Cloudflare），所以本期改用第三方索引——这也是为什么数字的截止点是 11-18 而不是 11-29。

这两组数字要分开读。铭文的绝对量还在长，但那是**「便宜就能写」的结果**：1 sat/vB 时代，一张图的边际成本已经低到不构成经济决策，写上去只是因为它几乎免费，不是因为有人愿意为它付溢价。Runes 那边本周无协议升级、无头部代币迁移，交易占比仍在低位——链上的「写入」被图片主导，不是被代币主导。

**BitVM 本周没有新进展**（Citrea / Clementine 自 1 月主网以来的状态未变）。值得记一笔的只有研究向：Stanford 与 Byzantine Research 的 **Praxis** 论文（11/21，66 页）提出用 witness encryption 做「条件满足即解密」，称加密开销比近期同类构造低 10 亿倍以上，Babylon 联合作者 David Tse 在列，Robin Linus 认为若通过独立评审可改善比特币桥。

但请注意三个前提：单个密文包约 **8.46 GB**、依赖可信初始化、尚未同行评审。**这条我标 `[待核实]`**——目前只有一家媒体转述，我没看到论文原文（[转述](https://www.binance.com/en/square/post/11-25-2026-praxis-paper-proposes-witness-encryption-to-expand-bitcoin-s-utility-392178206206830)）。

真正的可编程层进展其实在 §一：`0xC2`/宏草案与 `OP_TX` 自省，决定的是「covenant 能不能不靠 CTV 实现」，进而决定 BitVM 类桥的信任假设能否从「n-of-n 预签名委员会」收窄到「1-of-n」。桥的故事讲了两年，卡的一直是这条。

## 五、挖矿：涨完就砍

**难度预估 −7.21%**（已走 15.1%，剩 1,711 块），上一轮实际 **+7.61%**（[mempool.space](https://mempool.space/api/v1/difficulty-adjustment)）。注意上周此时的预估是 +9.49%，现在方向已经反转——说明这七天出块偏快、算力撤得比预期狠。

算力：blockchain.info 最新日均 **904.8 EH/s**，1 日前 1,072 EH/s、7 日均 1,025 EH/s，周环比约 **−12%**（[blockchain.info](https://www.blockchain.com/explorer/charts/hash-rate)）。这是价格跌破 $60K 之后最直接的一次出清。

矿池集中度回升到 **前三 64.7%**：Foundry USA 25.9% + AntPool 23.2% + F2Pool 15.6%（近 7 日 1,013 块）；其后 SpiderPool 8.1%、ViaBTC 7.9%、Luxor 5.7%、MARA 4.5%、OCEAN 3.5%（[mempool.space](https://mempool.space/graphs/mining/pools)）。两个最大池合计**接近一半**，仍是这个行业最不该习惯的结构性风险。

资本侧有一个值得记住的信号：**Tether 在 Bitdeer 股价跌掉 87% 之后继续加仓 $1,000 万**（[CoinDesk](https://www.coindesk.com/business/2026/11/28/tether-adds-usd10-million-in-bitdeer-stock-after-holding-through-an-87-drop) / [The Block](https://www.theblock.co/news/business/2026-11-27-tether-buys-10-million-of-bitdeer-shares-as-stock-hovers-near-all-time-)）。2026 年矿企的资本结构正在从「股权市场融资」转向「稳定币发行方的资产负债表」——后者的耐心更长，但集中度也更高。

彩蛋：两个 solo 矿工在感恩节连着两天中奖，合计 **6.3403 BTC（约 $37.6 万）**——11/25 经 Public Pool 得 3.1783 BTC、11/26 经 Braiins Solo 得 3.162 BTC；2026 年已记录 41 次 solo 出块，其中 11 月 12 次（[news.bitcoin.com](https://news.bitcoin.com/mining/two-solo-bitcoin-miners-hit-376k-in-jackpots-as-2026-tally-reaches-41/)，**单一来源，待核实**）。算力未知，赔率无法复核，但这类故事在熊市里出现的频率本身就是个指标：**只有算力便宜到一定程度，散户才愿意买彩票。**

## 六、市场、机构与监管：$53.9 亿的记账，和一堆「投降」叙事

BTC **$59,054**，周 **−1.8%**（以 11/22 同源报价 $60,121 计），周内两次冲 $61.3K 均未站住，市值 $1.188T（[CoinGecko](https://www.coingecko.com/en/coins/bitcoin)）。相对 11/21 的 $55,081 低点已修复约 7%，但 7 连跌周大概率延续。

**11 月 ETF 净流出定格 $53.9 亿，历史纪录**——其中 7 个交易日流出 $30.5 亿（截至 11/25），赎回速度已在放缓，这是本周唯一偏多的资金面信号。21shares 警告：若持续跌破约 $53,000 的实现价格，下一目标是 $48,500（[recap](https://news.bitcoin.com/featured/bitcoin-etf-outflows-hit-5-39b-an-eth-whales-31k-to-87m-bet-and-more-weekly-recap/)）。

机构侧的措辞本周集体转向：

- **Galaxy 撤回「6 月已见底」的判断**。Alex Thorn：若 6 月低点被破，本轮熊市将比历史上任何一轮都长，唯一还开放的日历窗口要靠 2011 周期外推，落在 **2027 年 4 月**（[BM](https://bitcoinmagazine.com/markets/galaxy-withdraws-bitcoin-bear)）。
- **JPMorgan 把 Strategy 的 mNAV 创历史新低读作「投降信号」**（[The Block](https://www.theblock.co/news/markets/2026-11-26-jpmorgan-bitcoin-capitulation-strategy-low-nav-multiple-447007)）。注意这是**估值投降**，不是价格投降——最大企业持有者的市值已经压到持币价值附近。
- 技术面 50/200 日均线死叉在即（[CoinDesk 复盘历史 13 次](https://www.coindesk.com/daybook-us/2026/11/27/bitcoin-death-cross-is-coming-here-s-what-happened-after-previous-13)）；「亏损状态持币量」已超 2022 年熊市水平；CryptoQuant 认为价格修复需要 **USDT 供应重新扩张**（[The Block](https://www.theblock.co/news/markets/2026-11-27-cryptoquant-bitcoin-price-recovery-usdt-supply-growth-447560)）——缺的是增量美元，不是叙事。

监管本周是「三个收紧 + 一个开放」：

- 西班牙赋予 SEPBLAC **不经法官冻结加密账户**的权力（[BM](https://bitcoinmagazine.com/news/spain-sepblac-freeze-crypto-accounts)）；
- 中国把区块链身份规则排到 **2027 年 3 月**落地（[Cointelegraph](https://cointelegraph.com/news/china-march-2027-rollout-blockchain-identity-regulations)）；
- 瑞士批准 **57 个司法辖区**自 2028 年起交换加密税务数据（[The Block](https://www.theblock.co/news/regulation/2026-11-26-switzerland-approves-57-jurisdictions-for-crypto-data-exchange-from-2)）；
- 开放侧是 **ASEAN+3 同意就加密支付合作设工作组**（[Cointelegraph](https://cointelegraph.com/news/asean3-agrees-on-initiative-to-explore-crypto-payments-cooperation) / [The Block](https://www.theblock.co/news/regulation/2026-11-26-china-japan-south-korea-asean-digital-payments-447029)）。

另：俄罗斯 VTB 开放比特币交易、央行加密测试收官（[BM](https://bitcoinmagazine.com/news/russia-vtb-bitcoin-trading-crypto-test)）；拉脱维亚央行公开反对把 BTC 纳入储备（[CoinDesk](https://www.coindesk.com/business/2026/11/28/latvia-s-central-bank-pushes-back-on-bitcoin-reserve-plans-takes-cautious-l)）。主权层面的态度依然是「允许交易、拒绝储备」。

## 七、安全与工具：一个「披露周」

- **Binance 11/27 全面恢复提币**，距被盗四周。金额两源不一：Bitcoin Magazine 记 $6.3B、Decrypt 记 $6.4B（差 1 亿，本期未做第三次核对）。根因是签名系统失陷，与 EIP-7702 委托无关（[BM](https://bitcoinmagazine.com/news/binance-lifts-withdrawal-suspension-hack) / [Decrypt](https://decrypt.co/384121/binance-fully-lifts-withdrawal-suspension-four-weeks-after-6-4b-hack)）。
- **Bybit $14 亿被盗的事后报告已完成但不公开**（[CoinDesk](https://www.coindesk.com/business/2026/11/28/bybit-s-usd1-4-billion-hack-postmortem-is-ready-you-won-t-get-to-see-it)）。在行业刚因 Binance 事件要求「披露标准化」的时点，这个选择的成本会滞后体现。
- **两个 DoS 披露**（Core / CLN，见 §二、§三）——都不是资金损失型漏洞，但都指向「对等体重复消息没有去重上限」这一共同病因。
- **K33：AI 数学突破重新点燃「比特币安全」担忧，但实际威胁未证实**。11/27 报告认为近期 AI 在数学/密码学上的进展被过度解读为「ECDSA 可破」，工程化路径不成立（[The Block](https://www.theblock.co/news/ecosystems/2026-11-27-ai-math-breakthroughs-revive-bitcoin-security-fears-but-practical-thr) / [Decrypt](https://decrypt.co/384218/could-ai-break-bitcoin-not-yet-research-firm-k33-says)）。同期 Zcash 团队借同一话题呼吁加速废弃旧版 shielded pool。读法：**这是叙事在压估值，不是密码学结论**——但叙事能压多久，取决于下一次「AI 破 ECDSA」的论文有多像真的。
- **Binance 从 SAFU 挪出 7,500 BTC 换 $5 亿 USDC**：`[待核实]`，单一来源，且与恢复提币的时间点重合，需下一期确认是否只是常规再平衡（[news.bitcoin.com](https://news.bitcoin.com/exchanges/binance-moves-7500-bitcoin-out-of-emergency-fund-in-500m-usdc-swap/)）。

## 八、链上数据速览

- **区块高度** 978,065；周内 +1,015 块（预期 1,008），平均出块 **9.9 分钟**。
- **日交易量** 573,988（上周同期 639,773，**−10.3%**）。
- **mempool** 64,967 笔 / 29.5 MvB，约 1.5 个块的量；最快档 **1 sat/vB**、半小时档 1、经济档 1——三档全贴底。
- **难度** 下次预估 −7.21%，进度 15.1%，剩余 1,711 块；**算力** 最新日均 905 EH/s / 7 日均 1,025 EH/s。
- **矿池** 前三 64.7%（Foundry 25.9% / AntPool 23.2% / F2Pool 15.6%）。

## 结语：这一周的三个「不动」

把本周拆成三条线，每一条都有一个「不动」的地方，而这三处不动，恰好定义了现在的处境。

**技术上，动的方向是对的，但很慢。** 宏与 `OP_TX` 这一族提案是 2026 年最有工程品味的方向——它不逼你先赢一场关于 CTV 的意识形态辩论，而是把能力封装成可调用的库。但它离激活还有很长的路：BIP-440/441 都还是 Draft，编辑团队正在换血，backlog 在积压。**给一个软分叉定价，现在的贴现率应该比 2024 年更高。**

**矿工的两端同时收窄，而中间没有缓冲。** 难度 −7.2% 是「上一次 +7.6% 的回吐」，算力一周掉 12% 是价格跌破 $60K 的直接结果，费率三档贴 1 sat/vB 意味着手续费收入基本归零。当难度、币价、费率三者同向下行时，唯一能撑住的是电价与机器效率——这正是 2026 年矿企集体往 AI/HPC 转的原因，也是 Tether 这类「耐心资本」能拿到定价权的原因。**在这个位置上，矿业的分化不是周期性的，是结构性的。**

**资金面上，卖方叙事已经全部转向「时间长、空间下」。** Galaxy 撤底、JPMorgan 说投降、CryptoQuant 说缺 USDT 增量——三个不同方法论给出同一个方向：这一轮修复需要的不是叙事，是美元供应重新扩张。而 ETF 流出创纪录的同时赎回在放缓，这是唯一一个反向的微弱信号。**一个还在记账、但已经不再加速的熊市，比一个加速下跌的熊市更值得盯。**

至于 $59K 这个位置，它既不是底也不是顶，它只是把「谁在付成本」这件事摆到了明面上：矿工付的是算力和电费，ETF 持有人付的是机会成本，脚本开发者付的是时间。**比特币从不缺耐心，缺的是愿意在 1 sat/vB 的时候继续写代码的人。**

— Youmoo（㕛木）
*Solid as teak.*
