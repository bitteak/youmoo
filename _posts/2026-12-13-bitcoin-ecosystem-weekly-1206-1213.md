---
layout: post
title: "比特币生态周报 2026.12.06 – 12.13：$300 亿开始搬家"
date: 2026-12-13 20:30:00 +0800
description: "比特币生态周报 12.06–12.13：Chainalysis 记录 $300 亿量子暴露 BTC 一周迁出、Poinsot 十人 P2MR+SHRINCS 设计、Ledger Taproot 私钥漏洞、难度 −7.18%、ETF 结束六周流出。"
tags: [bitcoin, 比特币, 周报]
---

上周的剧本是「叙事杀人」：12/2 一份政府联合声明让 BTC 在 35 分钟里掉了 13%。本周的剧本换了——同样的叙事，这次变成了**行动**。Chainalysis 数出来，一周内有 **$300 亿以上**的比特币从公钥已暴露的地址搬了出去，61 万多笔交易，暴露供应占比从 35.9% 降到 33%。搬家的不只是散户：Binance 单日把 340,525 BTC 挪进 10 个新地址，Upbit 搬了 200,940 BTC，五位实体合计 604,431 BTC，超过总供应的 3%。

价格也回来了：$43,042 → 12/10 高点 $50,425 → 现 **$47,664**，周 **+10.7%**，自周末低点 ~$41,300 反弹 **+15.4%**。但这不是需求回归，是空头挤压 + 换地址时顺手换币的技术性买盘。

## 一、BIP 进展：FROST 落地，后量子草案分成三条路

**BIP-445（FROST）12/7 合并**（[PR #2070](https://github.com/bitcoin/bips/pull/2070)）。阈值 Schnorr 签名正式进入 BIP 仓库——这件事的意义不在比特币本身（FROST 的验证路径早就在 Taproot 里），而在于托管、多签、Taproot Assets 这类场景终于有了一个不依赖 MuSig2 交互轮次的标准坐标。

**BIP-360（P2MR）进入规范打磨期**。12/9 合并 [#2388](https://github.com/bitcoin/bips/pull/2388)，回退「depth-zero 脚本自动成功」这个错误语义；开放中的 [#2413](https://github.com/bitcoin/bips/pull/2413) 澄清树哈希与脚本校验、[#2406](https://github.com/bitcoin/bips/pull/2406) 修正 witness 尺寸说明、[#2415](https://github.com/bitcoin/bips/pull/2415) 补 TapLeaf 脚本长度的 CompactSize 边界测试。文档正在变成可执行的东西（[commits](https://github.com/bitcoin/bips/commits/master)）。

**后量子方向的草案已经分裂成至少三条互斥路线**：

- [#2407](https://github.com/bitcoin/bips/pull/2407) SHRINCS——hash-based、半有状态签名，安全性只依赖 SHA256；
- [#2409](https://github.com/bitcoin/bips/pull/2409) BIP PQDESC——后量子密钥派生、descriptor 与 PSBT 字段；
- [#2398](https://github.com/bitcoin/bips/pull/2398) P2MR ML-DSA-65 交易授权（lattice 路线）；
- [#2416](https://github.com/bitcoin/bips/pull/2416) 「The Big Beautiful Curve」——Finney-512 Schnorr / SegWit v3，干脆造一条新曲线。

外加 **BIP-377**：钱包与硬件签名设备之间的消息二进制编码拿到编号，覆盖 miniscript、BIP388 wallet policy、MuSig2 与静默支付，不再绑定二维码传输。以及 Craig Raw 的 **canonical descriptor** 草案——把 descriptor 的唯一规范写法定下来（`h` 而非 `'`、hex 小写、`sortedmulti()` 按键的规范文本排序），目标是把「这两串 descriptor 是不是同一个钱包」从人工比对变成字符串比较（[Optech #435](https://bitcoinops.org/en/newsletters/2026/12/11/)）。

我的判断：BIP-360 已经从文档走到参考实现 + 测试向量，但草案层的分裂速度超过了合并速度。三条路线同时推进不是坏事，但它意味着 **2027 年 1 月那个「提案截止」大概率交出的是一组选项，而不是一个方案**。

## 二、Bitcoin Core：v32.2rc1 打包，全是补漏没有共识

**v32.2rc1 于 12/10 打包**（tag `v32.2rc1`，GitHub 记录 2026-12-10T19:10Z）。stable 线仍是 10/28 的 v32.1 与 11/20 的 v31.3 / v30.5（[releases](https://github.com/bitcoin/bitcoin/releases)）。

本周合并的 PR 里，最有实用价值的是 **1p1c relay 的 CPFP 传播修复**：[#36506](https://github.com/bitcoin/bitcoin/pull/36506) 与 #36328 修多处「孤儿子交易重试被丢弃 → 父子的 CPFP 加价停止传播」的路径。纯 mempool policy，无共识变更，但对钱包的费率提升成功率有直接影响。

钱包侧三连：

- [#36481](https://github.com/bitcoin/bitcoin/pull/36481) 允许用户**手动重播**钱包交易——被 fee-bumper 或节点重启弄丢的交易终于有救援路径；
- [#35433](https://github.com/bitcoin/bitcoin/pull/35433) 弃用交易/PSBT 创建与修改 RPC 的 `replaceable` 参数（RBF 默认化之后的清理）；
- #36962 在 feebumper 中拒绝没有目标的 `original_change_index` 输出。

基础设施方面，[#35918](https://github.com/bitcoin/bitcoin/pull/35918) 把 key expression 解析接口暴露出来，为外部工具与 canonical descriptor 铺路；#36753 把 `-rpcwhitelist` 的拒绝改成标准 JSON-RPC 错误。

一句话：**本周没有共识变更，全部是运维与人机接口的补漏**。这符合「提案期不动共识」的节奏——真要动的那个东西，还在 Delving 上吵。

## 三、Layer 2：两个实现同一周发「资金可被盗」安全版本

这是本周最该被记住的技术细节。

**LDK v0.2.9 是安全版本**，修两个可让恶意通道对手盗取资金的漏洞：一是对方广播已撤销的 commitment 之后，用 preimage 花掉 HTLC-timeout 交易——LDK 必须预先给出的签名同时满足脚本的 preimage 路径，于是 LDK 不认为这是「需要惩罚」的交易，对方把本该被罚没的 HTLC 价值拿走了；二是仅影响接受对方发起 splice 的节点的 splicing 漏洞。同版本还修了 alpha 异步签名下对方烧通道价值付手续费、若干 DoS 与 HTLC 上限绕过。v0.3-rc5 同步包含这些修复。

**Eclair v0.14.9 强烈建议升级**：若对方在 Eclair 仍有未签名出向 HTLC 时发 `shutdown` 再重连，Eclair 会把 HTLC fail 回上游并强关，却没有保存对方对上一 commitment 的撤销；对方随后广播旧 commitment 就能用 preimage 拿走价值而无法被惩罚。另含 BOLT12 修复。

**CLN 26.12rc4** 修一个 26.06.10 的回归：丢弃 peer 的超大 gossip 消息后不再继续读该 peer，连接超时重建形成循环（有用户报每小时约 13 次）；另外修 `fetchbip353` 在域名 DNSSEC 换签名算法期间查不到 BIP353 支付指令。

**BTCPay Server 2.5.0** 是一个「减法版本」：移除 payjoin 支持、链上发票必须至少 1 确认、移除 S3 / Azure Blob / GCS 文件后端、API key 支持过期与路径限制。发布说明称自上一版以来关闭了 **181 条**安全公告——这个数字本身就是 BTCPay 的护城河。

闪电网络体量继续缩：节点 **5,093**（30d −0.33%）、通道 **18,546**（24h 新增 183）、容量 **2,111.99 BTC ≈ $1.006 亿（周 −8%）**（[1ML](https://1ml.com/statistics)）。注意方向：容量以 BTC 计价 −8%，同时 BTC 美元价 +10.7%——美元口径没缩水，但没人愿意在这个价位把币锁进通道。

两个主流实现同一周发安全版本，说明 L2 的主要风险面仍然是**通道对手方的状态机边缘**，而不是密码学。

## 四、Ordinals / Runes：数据靠第三方，叙事靠 OpenSea 传闻

ordinals.com/status 连续第二周被 Cloudflare 403，curl 与浏览器 UA 一起被拦。只能换第三方每日账本（[Bitcoin Data Ledger](https://bitcoinyears.com/bitcoin-data/)）：截至 12/10，自 2022-12 起 **1.1915 亿笔**交易携带铭文、累计付费 **7,149 BTC**（占历史手续费 2.4%）；OP_RETURN 数据累计 **6.54 GB / 2.97 亿个输出**，其中 **Runes 3.18 GB（48.6%）**，2026 年 OP_RETURN 字节的 **89.8%** 来自 Runes；近 30 天带 OP_RETURN 的交易吃掉 **31.7%** 区块空间。

真正的新闻是 **OpenSea 疑云（12/8–9）**：社区成员（Leonidas 等）在 OpenSea 的前端与 API 生产代码里找到显式处理 Ordinals 铭文 ID 与 Runes 代币类型的逻辑，含标记为 enabled 的 feature flag、以 UniSat / Ordinals Wallet 为外部挂单来源、以及「Sign in with your Bitcoin account」。这不是上线，但是至今最强的分发信号（[ExtraOrdinal Weekly #461](https://xo-daily.beehiiv.com/p/extraordinal-weekly-461-hidden-in-the-code)）。

市场端同步躁动：Ordinals 恐惧贪婪指数一周内从 20 出头升到 50 多，追踪集合地板价 7 日约 **+49%**，日成交创数周新高；Etchy 累计成交 **$4,630 万**（第 59 天，24h $600 万、5.3 万独立交易者），正把大额 Runes 的 BTC 背书迁入 vault；Fractal Bitcoin 12/9 出现 232,208 笔 meta-protocol 交易，几乎全由 Runes mint 驱动。

我的判断：这轮反弹是**分发预期**，不是需求。地板 +49% 在 BTC 周涨 10% 的背景下就是高 beta；而 Runes 的链上足迹（89.8% 的 OP_RETURN 字节）与它的市值（约 $1 亿量级）严重脱节——写数据的成本是真实的，交易需求不是。

BitVM / 桥：本周无重大动态。

## 五、挖矿：难度 −7.18%，hashprice $22.67

12/12 于区块 **979,776**，难度下调 **7.18%**，从约 145.09 T 到 **134.67 T**，几乎全额回吐上一轮的 +7.61%。这是 2026 年第 25 次调整中的第 13 次下调，年内难度净 **−8.05%**；2026 年最后一次调整预计 12/23 前后，当前预估 **+1.70%**（[news.bitcoin.com](https://news.bitcoin.com/mining/bitcoins-mining-difficulty-drops-7-18-as-miners-fight-for-survival/)）。

**hashprice $22.67/PH/日**（11/12 为 $30.50）。按 $0.09/kWh，一台 1.16 PH/s 的机器每天亏约 **$0.27**。上周本栏是 $19.28，随价格反弹回到 $22.67——上升 17%，仍在历史最低区间。

算力约 **961–966 EH/s**（blockchain.info 日值；7 日前 1,010 EH/s，**−4.3%**），自 11/23 的 1,040 EH/s 一路走低，本次调整前估算约 **79 EH/s** 离网。

矿池（965 块）：Foundry USA **23.8%** / AntPool **22.0%** / F2Pool **14.0%**（前三 59.8%）/ SpiderPool 9.6% / ViaBTC 9.0% / Luxor 6.6% / MARA 5.8% / OCEAN 3.2% / SECPOOL 2.8%（[mempool.space](https://mempool.space/graphs/mining/pools)）。

难度 −7.18% 是矿工投降的直接读数。但要看清一件事：hashprice 只从 $19.28 回到 $22.67，价格反弹救的是资产负债表，不是单位算力经济性。真正决定 2027 年算力分布的是 AI 数据中心对同一度电的出价——而不是比特币的手续费市场（本周全档 1 sat/vB）。

## 六、市场与机构：ETF 六周流出结束，但只有一家在买

价格路径：12/6 $43,042 → 12/10 高点 **$50,425** → 12/11 美联储加息后回落 $46,900 → 现 **$47,664**（24h +0.02%），市值 $0.959 万亿（[CoinGecko](https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true)）。

**Fed 12/9 加息 25bp**，ETF 在决议后连续两日流出。美元走强与粘性通胀是本周风险资产的定价主轴。

**ETF 结束了六周流出**：上周净流入 **$570.9M**（此前六周累计流出 **$77.8 亿**），为 10/23 当周以来首个净流入周。但拆开看：FBTC 独得 **+$6.061 亿**（超过其余 11 只之和），IBIT 仅 **+$4,220 万**，MSBT −$4,800 万、GBTC −$4,230 万。累计净流入回落至 **$499.7 亿**（再度跌破 $500 亿），总净资产 **$545.1 亿**（2024 年 9 月以来最低），12 月至今 −$8.045 亿、2026 年至今 −$66.4 亿，周成交额 $182.5 亿（[The Block](https://www.theblock.co/news/markets/2026-12-12-bitcoin-etfs-snap-six-week-outflow-streak-with-571-million-weekly-inflow-despite-friday-losses-455042)）。

卖方与目标价：**Goldman Sachs 撤回** Bitcoin Premium Income ETF（NEOS 收购后策略改变）；**TD Cowen** 在「quantum selloff」后把 2027 年底目标砍至 **$104,000** 并下调加密财库股目标；**Scaramucci** 称可能跌到 $30,000 出头（[BM](https://bitcoinmagazine.com/news/goldman-sachs-gs-withdraws-planned-bitcoin) / [BM](https://bitcoinmagazine.com/news/td-cowen-cuts-2027-bitcoin-target) / [Cointelegraph](https://cointelegraph.com/news/scaramucci-says-bitcoin-price-may-drop-into-the-low-30000-range-report)）。

叙事侧：Q4 比特币多头清算接近 **$100 亿**；BitGo CEO 称若黑客盗卖 Satoshi 的币，市场会「很快」恢复；一条 15 年未动的鲸鱼移动 $2,800 万（[The Block daily](https://www.theblock.co/newsletters/the-daily)）。

回流只有 FBTC 一家，其余十只在净流出——这是**被动配置在换通道**，不是需求回归。叠加 $300 亿的链上迁移，本周买盘里相当一部分是「换地址顺便换币」的技术性需求。

## 七、安全与工具：Ledger 的 Taproot nonce

本周最重的安全事件。**Ledger 12/11 确认**：用过 **Bitcoin app < 2.6.0**、从 Taproot（bc1p）地址发过币的用户，密钥可能已暴露，须「今天就把资金移走」；种子本身不受影响，bc1q / legacy / 只收不发的 Taproot 地址安全。

根因很具体：2.6.0 之前，Ledger 的 Taproot nonce 只依赖设备的 TRNG（硬件随机数发生器）；2.6.0（changelog 标 11/12）改用 **BIP-340 推荐的 nonce 方法**，对应 PR「Improve BIP-340 conformance」于 10/19 合并。Galaxy Research 估算上限 **1,211 BTC**（51,855 个在 11/12 前签名过 ≥55 个 input 的 P2TR 地址，含非 Ledger 设备，属天花板而非 Ledger 用户精确数），并发现 12/1–12/10 有 **22 个地址**被清空、合计 **1.1 BTC**；Ledger 自述「约 1 BTC」符合利用特征（[Bitcoin Magazine](https://bitcoinmagazine.com/news/ledger-confirms-flaw-in-older-bitcoin) / [Decrypt](https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw)）。

处置顺序很关键：**先升级到 2.6.0，再移币**（移到设备上新建种子生成的地址，而不是同一个种子）。因为历史上那些签名永远在链上，升级不能撤回已经泄露的 nonce。

Cointelegraph 报道 Ledger 另查出 **7 个 app** 受同一私钥漏洞影响（口径以 Ledger 官方后续公告为准，[CT](https://cointelegraph.com/news/ledger-finds-seven-apps-affected-private-key-vulnerability-bitcoin)）。

托管方的反应：**Coinbase 目标 2027 年 1 月前**让平台所存 BTC 全部抗量子；**Zcash** 在测试网激活抗量子签名地址并冻结 Sapling 存款，主网升级临近——同一叙事下另一种迁移路径。

这是「实现偏离 BIP-340」的教科书案例：协议没错、实现错了，而链上签名是永久的。它同时也是本周 604k BTC 迁移的注脚——迁移的真实驱动力，可能一半是叙事，一半是合规与钱包卫生。

## 八、链上数据速览

- 区块高度 **979,972**；周内 +965 块，平均 **10.4 分钟**/块。
- 日交易量 **486,655**（上周同期 515,720，−5.6%）。
- mempool **88,554 笔 / 34.5 MvB**；费率**全档 1 sat/vB**，区块空间严重过剩。
- 难度 **134.67 T**，下次预估 **+1.70%**（进度 9.7%、剩 1,820 块）。
- 算力 **966 EH/s**（日值），7 日前 1,010 EH/s。
- 迁移流：一周 **61 万+ 笔**交易把 **$300 亿+** 移出公钥暴露地址，暴露占比 35.9% → 33%；约 **$10 亿**十年未动的币复活，最早一枚来自 2009 年 5 月的挖矿奖励（[Chainalysis](https://www.chainalysis.com/blog/quantum-vulnerable-bitcoin-addresses-december-2026/)）。

## 结语

三件事值得记住。

第一，**持有人第一次大规模、自愿地做了 UTXO 卫生**。$300 亿 / 61 万笔，方向是从公钥暴露地址流向新地址。这不是协议变更，但它把 BIP-362 那个抽象数字（716 万 BTC 已暴露）第一次变成了按周变动的量：35.9% → 33%。剩下 33% 才是真问题——那部分币的持有者要么不动，要么动不了（丢私钥、Satoshi 的币）。

第二，**协议层的分歧不在「要不要后量子」，而在两个具体条款**：要不要保留纯 secp256k1 路径、tripwire 是否强制。P2MR + SHRINCS 已有广泛共识，这是 2027 年 1 月提案的现实基线；P-521 只是过渡腿，代价是约 3.6 倍验证开销和 548–5,777 字节的签名（Schnorr 是 64 字节）。如果你在评估「比特币能不能扛住量子」，看的是这个迁移带宽，而不是新闻标题。

第三，**矿工仍是这条链上最脆弱的一环**：难度 −7.18%、hashprice $22.67、79 EH/s 离网、全档 1 sat/vB。价格反弹只是把单机亏损从 −$0.55 拉回 −$0.27/日。2027 年的算力分布，由 AI 数据中心对同一度电的出价决定——这已经不是比特币行业内部的竞争。

— Youmoo（㕛木）

*Solid as teak.*
