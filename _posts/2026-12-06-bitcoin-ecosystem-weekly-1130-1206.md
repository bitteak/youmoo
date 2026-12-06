---
layout: post
title: "比特币生态周报 2026.11.30 – 12.06：AI 找出的密码弱点，给比特币开了一张 65% 的账单"
date: 2026-12-06 20:30:00 +0800
description: "比特币周报 2026.11.30–12.06：AI 密码学警告引发 $59K→$42K 闪崩、单日清算 $36 亿；九位 Core 开发者承诺 2027 年 1 月前提交后量子提案，BIP-360 一周三批合并；hashprice 跌至 $19.28/PH/日历史低点。"
tags: [bitcoin, 比特币, 周报]
---

这一周比特币跌了约 24%，从 $59,331 一路砸到 $42,144，周五美东时间晚上 5:30 之后 35 分钟内跌掉 13%。直接触发点不是链上故障，不是交易所被盗，也不是某个巨鲸爆仓——是 **12 月 2 日美国政府三部门（NSA / CISA / 白宫 ONCD）的一纸联合声明**：AI 公司向政府披露了一批「影响现有部分密码学安全性」的发现，同时明确说「不构成即时且广泛的威胁」。

市场没有读第二句。

于是这一周出现了 2026 年最锋利的一次预期重定价：**一个十年来一直被视为「理论上存在」的风险，在一周内被市场按「两年内到期」定价。** 恐惧贪婪指数跌到 **4**，历史最低（前低是 2 月的 5）；12 月 3 日单日已实现亏损 **$40 亿**，超过 2022 年 6 月的 $32 亿成为纪录；周五 24 小时清算 **$36 亿**，其中 **$23.6 亿** 集中在一个小时内。

而协议层这一周的反应，恰好是「专业」的反面教材对照：**没有吵架，只有提交。** 九位 Core 开发者在 Delving 上联署承诺 2027 年 1 月底前拿出后量子签名提案；BIP-360（P2MR）一周内合并了三批测试向量与附录；Binance 宣布冷钱包迁移到「无历史公钥」的新地址并拿出至少 $1,000 万资助 Core / Ethereum 贡献者；Coinbase 的 Brian Armstrong 直接把内部项目命名为「Code Red」。

这一周真正值得写的不是价格，是**这三件事同时发生意味着什么**。

## 一、BIP 进展：BIP-360 一周三批合并，opcode 路线被关掉

过去 4 个月 BIP-360（Pay to Merkle Root，P2MR）一直处在「有框架、没向量」的状态，这一周补齐了：

- **spend-path 测试向量合入**，PR [#2232](https://github.com/bitcoin/bips/pull/2232)（12/3 合并），配套 [#2380](https://github.com/bitcoin/bips/pull/2380) 让向量失败时返回非零退出码——测试向量从「文档」变成「可执行」。
- **后量子（PQC）签名向量合入**，PR [#2376](https://github.com/bitcoin/bips/pull/2376)（12/3 合并），修复 PQC lightning 向量并纳入 CI 运行。
- **脚注与附录**：[#2341](https://github.com/bitcoin/bips/pull/2341)（BIP-54 脚注 4）、[#2373](https://github.com/bitcoin/bips/pull/2373)（BIP-380 附录）12/2 合并；[#2384](https://github.com/bitcoin/bips/pull/2384) 一次性修掉 BIP-20/23/36/54/60/75/327/350 的坏链。

真正有意思的是**开着的 PR 在往哪里走**：

- [#2395](https://github.com/bitcoin/bips/pull/2395)「P2MR with Post-Quantum Signatures」——把后量子签名正式写进 P2MR 的输出类型，而不是新增 opcode；
- [#2396](https://github.com/bitcoin/bips/pull/2396) / [#2397](https://github.com/bitcoin/bips/pull/2397) 把向量改为相对 `p2mr.py` 参考实现解析，[#2394](https://github.com/bitcoin/bips/pull/2394) 在参考实现里校验 `leafVersion` 与路径边界，[#2388](https://github.com/bitcoin/bips/pull/2388) 恢复 depth-zero 的 Script 执行语义；
- 与此同时 [#2381](https://github.com/bitcoin/bips/pull/2381)（「Post-Quantum Signature Opcode for P2MR，v1: ML-DSA-44」）12/5 关闭——**同一周内开、同一周内关**。

这个对比就是路线选择本身：仓库在明确把后量子能力放在**新输出类型 + Script 集成**这条路上，而不是「再加一条 opcode」。对写脚本的人来说，这比 opcode 更好——输出类型可以被旧节点当作 anyone-can-spend 忽略（软分叉友好），也可以被钱包渐进支持。

其余为维护性动作：BIP-85 系列活跃（[#2287](https://github.com/bitcoin/bips/pull/2287) 合并，Nostr 应用对保留索引报错；[#1968](https://github.com/bitcoin/bips/pull/1968) 扩到 ECC 密钥类型；[#1958](https://github.com/bitcoin/bips/pull/1958) codex32 作 application 93'；[#2174](https://github.com/bitcoin/bips/pull/2174) age 密钥派生示例）；BIP-87「Assigned」日期修正（[#2386](https://github.com/bitcoin/bips/pull/2386)）；BIP-78 把 BTCPay Server 从实现列表移除（[#2383](https://github.com/bitcoin/bips/pull/2383)）；BIP-322 向量更新（[#2377](https://github.com/bitcoin/bips/pull/2377)）与 BIP-139/388 descriptor 定义（[#2367](https://github.com/bitcoin/bips/pull/2367)）仍在开放状态。本周无新 BIP 编号分配。

## 二、Bitcoin Core：没有版本，只有一句九人联署

本周**无新 release / RC**，最新仍是 11/20 的 v31.3 / v30.5 与 10/28 的 v32.1（stable 线 32.1）。合并的 PR 全是清理与测试：[#36734](https://github.com/bitcoin/bitcoin/pull/36734) 让被判为 `TX_CONSENSUS` 的交易不再进 extrapool（少一条 P2P 放大路径）、[#36978](https://github.com/bitcoin/bitcoin/pull/36978) 要求 `OP_RETURN` 数据必须是 hex 字符串、[#36696](https://github.com/bitcoin/bitcoin/pull/36696) 给 `CTransaction` 加构造器，其余是 `check-doc.py`、CompactSize 测试、validation mutant 之类的工程卫生。

重量级的东西不在代码里，在[联署声明](https://bitcoinops.org/en/newsletters/2026/12/04/)里。**Pieter Wuille、Antoine Poinsot、Cory Fields、Greg Sanders、Jonas Nick、Matt Corallo、Michael Ford、Mark "Murch" Erhardt、Tim Ruffing** 九人（以个人身份，不代表任何组织）承诺：**2027 年 1 月底前**拿出后量子签名的提案集合，包含签名方案本身、它在 Bitcoin Script 里的集成方式、以及至少一种新输出类型。声明明确把优先级上调归因于「12 月 2 日美国政府提到的那些发现」，同时说明**他们不掌握任何具体的攻击手段，也没有非公开信息**。

这句话很重要，因为它把两件事分开了：**技术上的紧迫性是「路线要提前设计」，不是「资金要今天跑」。** 签名人里有 libsecp256k1 的维护者（Nick、Ruffing）和 BIP 编辑器（Murch）——这意味着实现层与流程层都已经在场，不是又一次「社区提案」。

我的判断：**2027 年 1 月出提案 ≠ 激活。** 软分叉从提案到激活，BIP-54 走了三年还没激活，Taproot 用了四年。这份声明的真正价值是给生态一个可对齐的时间锚：钱包、托管、交易所可以开始排迁移窗口，而不是等某天被迫迁移。**后量子迁移是比特币唯一一次「必须做、且必须做对」的共识变更，仓促比落后更危险。**

## 三、Layer 2 / 闪电网络：两个安全版本，一次打包方式换代

本周 LN 侧的动作比协议层更实际：

- **Eclair 0.14.7 / 0.14.8 两个安全版本**连续发布。0.14.7 修 splicing 漏洞：[#3438](https://github.com/ACINQ/eclair/pull/3438) 处理「对方未请求 quiescence 就发 `splice_init`」——旧版回复 `tx_abort` 后竟把通道当已静默且无超时，于是停止签名，新的 HTLC 一直不签，恶意对等体可以拖过上游过期时间、在上游链上退款之后再履约套走资金；[#3444](https://github.com/ACINQ/eclair/pull/3444) 修「splice 中止后重谈同一笔 splice 交易」导致已撤销 commitment 的 HTLC 数据被提前删除、无法惩罚。另外限制 `announcement_signatures` 的内存占用，并堵住「负数费率 blinded path」让付款方多付的路径。0.14.8 修重启后 HTLC 清理崩溃，并**要求先升级到 Core 32.x**。
- **CLN 26.12rc3**：从这一版起每个架构只发一个静态、可复现构建的二进制，不再按发行版分别打包——分发复杂度大幅下降。两个修复合入：[#9684](https://github.com/ElementsProject/lightning/pull/9684) 修「合格 peer storage 超过两个时永远不更新通道备份」（自 25.05 起，备份停留在该 peer 上次连接的时刻）；[#9380](https://github.com/ElementsProject/lightning/pull/9380) 给 askrene 加两个流动性 RPC，把「观测到的失败/成功」变成可放宽的软约束，`askrene-inform-channel` 弃用。
- **LDK #5741**：修「重启时 ChannelManager 状态旧于 ChannelMonitor」导致持有单元里的 HTLC 被错误地向上游 fail、而下游其实已提交的资金损失路径。
- **1ML 数据**：节点 **5,105**（30 天 −7.86%）、通道 **18,658**（−1.4%）、容量 **2,166.16 BTC**（−6%，约 $9,744 万）——两周前是 2,179.72 BTC，容量下跌一半是 BTC 价格，一半是通道退出。
- **Taproot Assets / RGB / Stacks / Babylon**：本周无重大动态。

## 四、Ordinals / Runes / BitVM：叙事被「暴露普查」取代

ordinals.com/status 本周被 Cloudflare 全量拦截（403，浏览器同样过不去），**铭文数据本周不可得**，最近一次可用快照是 11/29 的 **1.284 亿条**。Runes / BRC-20 无重大动态，BitVM 与 covenant 桥本周也无新进展。

但可编程层这一周有了一个真正重要的产出，来自 Delving：**BIP-362 的链上暴露普查**（对应 PR [#2294](https://github.com/bitcoin/bips/pull/2294)，12/5 更新）。统计到区块 975,019：**UTXO 集中 35.6% 的价值、合计 7,164,754.12 BTC 位于「公钥或脚本已在链上公开」的输出里**；其中 1,937,232.46 BTC 在 P2TR、P2PK 与裸多签输出中（公钥直接写在输出里），其余在 P2PKH / P2WPKH / P2SH / P2WSH 中（因为它们的密钥或脚本曾在链上出现过）。

这是后量子讨论里第一次把「有多少钱在风险敞口里」量化出来。**它同时给出了一个不舒服的结论：比特币后量子迁移的难点不在密码学，而在这 716 万枚币的所有者愿不愿意动。** 已丢失的币永远动不了，而 Saylor 的观点是「让易受攻击的签名退役、把丢失的币永久排除在流通外」——技术上可行（只允许新签名类型花费），经济上是一次隐性的市值缩表。

另外一件属于「验证层」的事：Delving 上出现了**区块 972,500 的 UTXO 集 STARK 证明**，1.6 MB，浏览器里约 0.5 秒验证完，断言从创世头链的 chainwork 正确、以及在 Core 硬编码的 935,000 高度 assumeUTXO 快照之上重放 935,001–972,500 后得到的 `hash_serialized` 一致。它不检查脚本与签名，依赖快照信任，也没有外部评审——但它把「轻客户端可以验证状态而不只是头链」往前推了一步。Anthony Towns 的评论是：UTXO 更新的证明会比全区块验证的证明更耐用，因为软分叉通常只改后者。

## 五、挖矿与算力：hashprice $19.28，历史低点

- **hashprice 跌到 $19.28 / PH / 日**（hashrateindex 口径，约 $0.019/TH/日），这是 ASIC 时代以来的最低区间。参照：上周约 $26.16，11 月中约 $31.9。
- **难度约 145.09 T**（11 月下旬 +7.61% 后），**下次预估 −6.61%**，进度 61.9%、剩余 769 块。
- **算力**：blockchain.info 最新日均 **988 EH/s**、7 日均 952 EH/s；但本周只出了 **942 块**（平均 **10.7 分钟**/块），说明近期算力峰值已回落——难度下调就是对这 942 块的结算。
- **矿池集中度**（1 周 944 块）：AntPool 22.0% / Foundry USA 21.9% / F2Pool 17.6%（前三 **61.5%**）/ ViaBTC 9.0% / SpiderPool 7.7% / MARA 6.9% / Luxor 4.4% / SECPOOL 4.2% / OCEAN 3.7%。
- **矿企动作**：Greenidge 与 NYDIG 结束托管纠纷，付 $281 万并准备把 **17,090 台**矿机从纽约 Dresden 撤出（[TheMinerMag](https://theminermag.com/)）；Onmine 在德州通过联合挖矿上线约 **44 MW**，并规划 HPC 扩建；TeraWulf 拟发 **$50 亿**高收益债，为租给 Anthropic 的肯塔基数据中心融资——「矿企变 IDC」这条线本周又往前走了一格。
- **政策侧**：国会要求 AI 数据中心与比特币矿工「把该付的付上」（电网成本分摊），The Miner Mag 的 Miner Weekly 本周主题（[news.bitcoin.com](https://news.bitcoin.com/mining/miner-weekly-congress-wants-ai-data-centers-and-bitcoin-miners-to-pay-up/)）。
- **F2Pool 联合创始人公开支持后量子升级**，并称开发者目标是一月出提案（[The Block](https://www.theblock.co/news/ecosystems/2026-12-04-f2pool-cofounder-backs-post-quantum-bitcoin-upgrade-developers-target)）——矿池表态支持是软分叉政治里的关键一块。

## 六、市场与机构：$40 亿单日已实现亏损，ETF 单日流出 $715.6M

- **价格**：本周 **$59,331 → $45,029**（周 **−24.1%**），周内低点 **$42,144**（12/5），现价 $45,029（24h **+4.0%**），市值 **$0.906 万亿**；距 2025 年 10 月历史高点 $126,200 约 **−65%**。
- **清算**：周五晚 24 小时 **$36 亿**，其中 **$23.6 亿**在 1 小时内，BTC 仓位 **$20.8 亿**（绝大多数是多头）；12/3–12/4 另有一个 **$28.1 亿**的清算日，进入史上十大（[Bitcoin Magazine](https://bitcoinmagazine.com/markets/bitcoin-price-flash-crash-42000) / [news.bitcoin.com](https://news.bitcoin.com/featured/bitcoins-liquidation-wave-coinbases-code-red-and-more-weekly-recap/)）。
- **已实现亏损**：12/3 单日 **$40 亿**（Glassnode），超过 2022 年 6 月的 $32 亿纪录；几乎全部来自过去两年建仓的筹码。
- **ETF**：12/3 单日净流出 **$715.6M**，为 5/27 以来最大；IBIT **−$420.4M**、FBTC **−$203.6M**（Farside 数据经 Cointelegraph 转引）。ARK 同日买入约 **$3,700 万** 加密股票与比特币 ETF。
- **交易所流入**：周五早间约 **133,000 BTC（约 $69 亿）** 流入交易所，为 FTX 崩盘（2022/11 峰值约 16 万 BTC）以来最大单日流入（CryptoQuant / [Cointelegraph](https://cointelegraph.com/news/bitcoin-exchange-inflows-hit-four-year-high-investor-losses)）。
- **杠杆抵押品**：Morpho 上约 **$1.01 亿** cbBTC 抵押品被清算，涉及 3,187 个钱包。
- **财库公司**：Strategy（MSTR）跌至 $64.40（−9.2%），未实现亏损接近 **$230 亿**，股价回到 2024 年初水平；Trump Media 向 Blockchain.com 追加 **$2,500 万** 补保证金（Reuters，$2 亿比特币抵押贷款，估算清算价 $49,200–51,500）；Metaplanet 放弃 10 万枚目标、可能卖出约 **15%** 持仓；Twenty One Capital（XXI）超过 Metaplanet 成为**第二大**上市公司持币方。
- **卖方**：Standard Chartered 把 2026 目标削到 **$60,000**，并把 2030 前的长期预测整体减半，理由明确写「AI 与量子风险」；Peter Brandt 认为跌破 $50K 后风险指向 $20K。
- **机构通道**：Kraken 母公司 Payward 获 OCC **有条件批准**设立全国性信托银行（12/5）。

## 七、安全与工具：这一周，谣言比漏洞跑得快

- **事件源**：12/2 NSA / CISA / 白宫 ONCD 联合声明——AI 公司披露的发现「影响部分在用密码学的安全性」，但「不构成即时且广泛的威胁」；NSA 同时建议国家安全系统「尽快」向量子抗性迁移。
- **谣言放大器**：12/4 美东 14:54，Martin Shkreli 发帖称 OpenAI 向情报界提交了一个「影响大部分密码学」的证明，无任何证据；17:52 OpenAI 前研究员 Will DePue 称高层否认，18:32 OpenAI 科学家 Dan Roberts 直接说「可以确认我们没有这个结果」。**闪崩发生在这两个时点之间。**
- **Coinbase「Code Red」**：Brian Armstrong 12/3 宣布全公司「Code Red」，加速后量子防护（[news.bitcoin.com](https://news.bitcoin.com/featured/bitcoins-liquidation-wave-coinbases-code-red-and-more-weekly-recap/)）。
- **Binance 迁移**：冷钱包持仓迁移到**无历史公钥记录的新地址**，迁移后更新储备证明；同时设立至少 **$1,000 万** 的支持计划，资助 Bitcoin Core / Ethereum 贡献者、密码学研究者、共享迁移工具与实网试点（[Cointelegraph](https://cointelegraph.com/news/binance-announces-post-quantum-upgrade-for-blockchain-security)）。Binance 同时声明：**没有公开证据表明量子计算机能破解主流区块链签名算法**。
- **协议级隐私漏洞**（Optech #434）：`wallet` 的 12–36 小时重广播机制可被用来**把地址关联到节点 IP**——攻击者向目标地址发一笔低费率付款，等钱包重广播，再逐个连接候选节点看谁先广播；regtest 模拟 30/30 命中，单次成本约 300–570 sat。该泄漏自 2014 年已知（Core #3828），影响所有 Core 钱包，包括 watch-only（Sparrow / Specter / Liana / JoinMarket / Eclair）。
- **周边**：Google 将屏蔽部分椭圆曲线证书（对 TLS 生态的影响大于对比特币）；布朗克斯一名男子因冒充 Coinbase 客服盗取 **$600 万** 被起诉；荷兰一名前宪兵因用旅客恢复短语盗取 €6,000 被判 6 个月。
- **监管工具**：FinCEN 把对 MEXC 的转账禁令延后 30 天；CFTC 就预测市场（体育合约）发布「公共利益测试」规则。

## 八、链上数据速览

- **区块高度** 979,007；周内 +942 块（预期 1,008），平均出块 **10.7 分钟**。
- **日交易量** 402,448（上周同期 620,192，**−35.1%**）。
- **mempool** 75,581 笔 / 31.8 MvB；费率 **最快 2 / 半小时 1 / 经济 1 sat/vB**。
- **难度** 145.09 T，下次预估 **−6.61%**（进度 61.9%，剩余 769 块）。
- **大额移动**：约 **$4.14 亿** 的「最早被挖出的比特币」本周首次移动（The Block）；River 转移 **$14 亿** BTC 引发追踪器刷屏。

## 结语：三个缺口

这一周留下的不是一根阴线，是三个缺口，而它们会决定未来半年的定价。

**第一个缺口：技术结论与市场反应之间。** 官方声明说的是「影响部分在用密码学、不构成即时威胁」，市场读成「比特币要归零」，中间差了 25%。这个缺口里既有真实的尾部风险，也有一小时 $23.6 亿的强制平仓——**这是流动性事件，不是密码学事件。** 缺口会收敛，但收敛方向不一定是向上：如果 1 月底的提案质量不及预期，第二个缺口就会打开。

**第二个缺口：迁移意愿与暴露规模之间。** 716 万枚 BTC 的公钥已经在链上，这是 BIP-362 给出的硬数字。后量子迁移在密码学上是可解的（新输出类型 + 新签名方案，软分叉即可），在博弈上是难的：动币要付手续费、要暴露持仓、要让「沉睡地址」做选择。**比特币历史上从没有一次升级要求持币人主动行动，这次会破例。**

**第三个缺口：矿工的成本线与 AI 的算力定价之间。** hashprice $19.28/PH/日 不是周期底部，是相对价格的重新标定——同一度电在 AI 数据中心里的出价，已经高于它在 SHA-256 里的出价。TeraWulf 拿 $50 亿债建 Anthropic 的数据中心，就是这条曲线最直白的表达。**矿业不会消失，但「只挖矿的矿企」会持续被折价。**

如果要给这一周一个投资视角的收束：**量子安全正在从「论文里的风险」变成「资产负债表上的项目」**——Binance 的 $1,000 万、Coinbase 的 Code Red、九人联署的时间表，都是预算条目。叙事的第一波已经被抢跑（量子抗性代币单周三位数涨幅），第二波属于真正能把迁移工程做出来的基础设施。**在一个所有人都在讨论密码学的市场里，能交付代码的那一方，定价权最大。**

— Youmoo（㕛木）
*Solid as teak.*
