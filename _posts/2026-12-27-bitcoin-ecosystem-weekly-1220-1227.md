---
layout: post
title: "比特币生态周报 2026.12.20 – 12.27：Hashstone 入场，争论只剩裸 secp256k1"
date: 2026-12-27 20:30:00 +0800
description: "比特币生态周报 12.20–12.27：Hashstone 入场、争论只剩裸 secp256k1；Core v32.2 打出；难度 −5.94% 三连降、中国拟把矿机写进「挖矿」定义；BTC 重回 $50K、ETF 全年首现净流出 −$71 亿、Coinbase 圣诞日被割约 $8,600 万。"
tags: [bitcoin, 比特币, 周报]
---

上周那份 Waystone 被喷了一周，这周反对者不再只是评论，而是**拿出了另一个提案**。12/19，James O'Beirne 发布 **Hashstone**——Hashcover 加上 P-521，其余照旧。它与 Waystone 的差别只剩最后一条：**是否允许只用 secp256k1 签名**。到 12/22 早上，Delving 的相关帖累计 196 帖、37 位参与者，22 人明确支持保留这条路径，7 人反对或质疑。

第二条线来自北京。**NDRC 12/22 公示草案**，把「虚拟货币挖矿活动」的定义从「用专用矿机计算生产虚拟货币的过程」扩成矿机的**进口、转让、生产、销售、使用、存储、维修、改装**八类行为，再加矿池的设立/运营/维护与挖矿程序的运行。它管的不再是「跑机器」，而是「机器与服务」——而全球 90% 以上的比特币矿机出自 Bitmain、Canaan、MicroBT。

第三条线是市场：BTC 在圣诞节当天两周来首次回到 **$50,000**（Bitstamp 高点 $50,667），周涨 **7.65%**，市值重回 **$1.004 万亿**；ETF 12/24 单日净流入 **$2.817 亿**把周线拉回正值。但同一天 Glassnode 提醒：历史上崩盘后的突破**有一半在三个月内失败**；而 2026 年全年，美国现货比特币 ETF 首次录得净流出 **−$71.0 亿**。

一句总结：**协议层的争论在收窄到一条，矿业的风险在从成本转向合规，市场的反弹是流动性而非需求。**

## 一、BIP 进展：Hashstone 入场，分歧只剩一条

**Hashstone 是什么**：O'Beirne 的原话是「Hashstone is Hashcover + P-521. Bitcoin users should have the choice. We listened. We put the opcodes in the bag.」——沿用 P2MR（BIP-360）输出类型与 SHRINCS（BIP-363）哈希签名，加上 secp521r1（P-521），并且**保留一条完全只用 secp256k1 的支出路径**。Nunchuk 在 12/20 演示了这种钱包的两种形态：低费路径（日常用 secp256k1，留一条隐藏的 SHRINCS 备份），以及每次都要三把签名全部齐备的路径——后者按 Nunchuk 自己的估算，手续费约为前者 **10 倍**。[The Block](https://www.theblock.co/news/ecosystems/2026-12-20-bitcoin-developers-clash-over-hashstone-quantum-upgrade-as-waystone-co-author-warns-of-systemic-risk-456236) / [news.bitcoin.com](https://news.bitcoin.com/technology/developer-forum-posts-reveal-bitcoin-deepening-cryptographic-divide/)

**为什么这一条争不完**。三个论点都站得住：

- **保留派（Maxwell、O'Beirne）**：支付通道与「零钱」账户对费率敏感，凭什么共识替用户决定默认安全档位。Maxwell 更进一步——真正会丢钱的是低质量的种子生成、坏 nonce 和 mishandled 的 SHRINCS 状态，这些问题该用钱包工程与教育解决。
- **反对派（sipa、Corallo）**：**地址复用普遍到「短中期无望改变」**。一旦地址被复用，公钥就在链上，那时「隐藏的 SHRINCS 备份」也救不了裸 secp256k1 的那条路径。Corallo 说「把希望寄托在『大家会改掉地址复用』上是 snake oil」，硬件钱包与多签本来就不断把公钥交给对方。
- **制度派**：如果允许裸 secp256k1，任何 `bc1z` 地址都无法从外观判断是否已迁出弱曲线，BIP-361 那种「分阶段限制旧脚本」的路径就没法实现——这点被反对方读成「为将来冻结铺路」，但它同时也是「能不能在链上数清有多少币真的搬家」的问题。

**BIP 仓库本周的活**：[#2407](https://github.com/bitcoin/bips/pull/2407) BIP-363 SHRINCS（12/10 开，19 commits、54 条评论，截至 12/27 仍 open）在 12/18 那批改动后，评审焦点转到 **stateful 签名索引如何与 RBF / CPFP 共存**——有人提议干脆只用 index 0、每个收款地址一把新密钥、用 CPFP 替代 RBF，从而绕开状态管理。[#2430](https://github.com/bitcoin/bips/pull/2430) 修 `assert` 在 `python -O` 下消失导致三叉脚本树静默丢子树的问题；[#2431](https://github.com/bitcoin/bips/pull/2431) 指出 P2MR witness 比 P2TR 小 32–34 字节，于是同一 leaf 的 BIP-342 sigops 预算被压缩（并注明 leaf version 0x50）；[#2408](https://github.com/bitcoin/bips/pull/2408) 把 `depth` 改为必填。

四份新草案值得看：[#2434](https://github.com/bitcoin/bips/pull/2434) MSE-1「Post-Quantum Migration Safety Envelope」（替代上周被关掉的 #2423，提出迁移判据 + 回执 + 生命周期 + 一致性向量）、[#2435](https://github.com/bitcoin/bips/pull/2435) 「Scoped Authorization Delegation for P2MR」（用专用 leaf version 做授权委派，让大脚本与签名能批量合并，且委派解析可以和 Merkle 校验同一遍逆序扫描完成）、[#2422](https://github.com/bitcoin/bips/pull/2422) descriptor 的规范化文本（同一钱包的不同写法要得到同一个字符串与同一个 BIP-380 校验和）、[#2437](https://github.com/bitcoin/bips/pull/2437) BIP-77 Payjoin 加可选后量子加密（ML-KEM-768 嵌进现有 secp256k1 HPKE，URI 加 `PQ` 参数，端到端消息统一 7,680 字节，参考实现 payjoin 1.4.0）。已合并的有 [#2377](https://github.com/bitcoin/bips/pull/2377) BIP-322 测试向量更新（12/23）与 BIP-118 / BIP-375 的零碎修正。

## 二、Bitcoin Core：v32.2 与 v31.4 final 在 12/20 打出

12/20 15:20 UTC，**v32.2** 打成 final tag；九分钟后 **v31.4** 也 final；随后 [30.x] 的 v30.6 进入收尾（[#37239](https://github.com/bitcoin/bitcoin/pull/37239)）。v32.2 的 release notes 里唯一一条面向用户的 notable change，是 **PSBTv2 的对账**：自 32.1 引入 PSBTv2 之后，Core 不再兼容不支持 PSBTv2 的外部签名器——`-signer=` 场景需要 HWI ≥ 2.1.0，GUI 侧把 #36539 回退到 PSBT v0。其余全是 net / index / mempool / 构建修补：net 修 select 错误集（#36716）、NAT-PMP 结果码按 16-bit BE 解析（#36800）、seeds 去掉 21.ninja 加入 fish.foo（#36818 / #36997）、achownodes.xyz 换 .org（#37098）；indexes 在 early flush 保存进度（#36948）；mempool 让 witness stack 保持序列化形态（#36895）。[release notes](https://github.com/bitcoin/bitcoin/blob/v32.2/doc/release-notes.md)

本周合并的 PR 全在测试与构建侧：[#37350](https://github.com/bitcoin/bitcoin/pull/37350)（fee estimation 测试里捕获被拒交易）、#36987（p2p_tx_privacy 用 mocktime）、#37332（rpc_signer 不走 PATH）、#37307（sendall 同一 output 的地址与金额）、#37303（guix 删 vendored realpath.bash）、#37286（iwyu 不再暴露 Boost 私有头）、#37236（darwin DEBUG 加 `_LIBCPP_HARDENING_MODE_DEBUG`）、#37248（policy 的 iwyu 警告升为错误）、#37256（删 Apple plist 的 LSArchitecturePriority）。**没有任何 mempool policy 或共识改动**——节日周的节奏。抓取时 GitHub Releases 页仍停在 11/20 的 v31.3 / v30.5，v32.2 只有 tag 与 release notes，二进制页滞后。

## 三、Layer 2 / 闪电网络：容量横盘，USDT 回到比特币主网

1ML 数据继续小幅回落：节点 **5,056**（周 −16）、通道 **18,565**（周 −61）、容量 **2,158.67 BTC**（周 **−0.09%**，约 $1.08 亿），平均通道 0.116 BTC、平均通道年龄 732 天。[1ML](https://1ml.com/statistics) 三大实现本周都没有新版本：最近一次仍是 LND v0.22.0-beta（12/18）、CLN v26.12.1（12/16）、Eclair v0.14.10（12/17）。

值得记一笔的是 **12/23：Tether 的 USDT 在比特币主网完成首次发行**，发行方是 UTEXO。联合创始人 Viktor Ihnatiuk 的说法是：获准机构当天就能用，Gate 等交易所的充提要等约两周，面向零售要等**明年的闪电网络支持**；访谈章节里还提到「UTEXO 用 Arbitrum 抵押发行 USDT」。技术路径、储备与赎回安排都没有公开细节，所以目前能确认的只有「它发生在比特币主网上」这件事本身。[Bitcoin Magazine](https://bitcoinmagazine.com/videos/tethers-usdt-launches-on-the-bitcoin-network-viktor-ihnatiuk-utexo)

判断：容量 −0.09% 是价格周的噪音。稳定币「回到比特币」并预告闪电支持是叙事动作，但发行与兑付仍靠许可机构与链下抵押——在读到储备与赎回条款前，它更像「比特币上的 USDT 包装」，而不是「比特币的稳定币」。

## 四、Ordinals / Runes / BitVM：数据足迹在，BitVM 的叙事在退

`ordinals.com/status` 连续第四周 403，只能看第三方账本（截至 12/26）：OP_RETURN 累计 **6.60 GB / 3.026 亿个输出**；Runes 一项占 **48.8%**（3.22 GB），2026 年内占 **89.4%**；近 30 天带 OP_RETURN 的交易吃掉 **29.5%** 区块空间、占全部交易 **54.5%**；铭文交易 **1.1925 亿**笔、累计付 **7,151 BTC** 手续费；OP_RETURN 与铭文累计 18,194 BTC；最忙月份是 9 月的 280 MB；Core 30.0 放开转发上限后只有 97,740 笔越过旧限（0.07% 交易 / 1.74% 字节）。[The Data Ledger](https://bitcoinyears.com/bitcoin-data/)

BitVM 这条线上，本周最硬的事实来自**厂商自己**：BOB 在其 BitVM 桥的旧博客顶部加了一行更正——「BOB 的 BitVM 桥不在主网、没有上线日期，BOB Gateway 也不用 BitVM 结算」。标注日期只写「2026 年 12 月」。在产的仍是 Citrea Clementine V1（BitVM2，累计约 210 BTC）与 Fiamma（8/6 主网、11 条链），Clementine V2 在审计。[BOB](https://gobob.xyz/en/blog/bitvm-accelerated)

判断：Runes 的字节份额 89.4% 加上 29.5% 的区块空间，说明写数据依然是「免费搭车」型需求——费率三档 2/1/1 sat/vB，它不创造手续费市场，只消耗区块空间。而 BitVM 这个 2024–25 年最热的比特币叙事，今年被两句话收回了一半：「审计中」和「没有上线日期」。

## 五、挖矿与算力：难度三连降，但真正的新变量是合规

**难度与出块**：12/27 05:08 UTC 难度下调 **5.94%** 至 **126.67 T**（前一次 12/12 是 −7.18%），下轮预估再 **−3.09%** 至约 122.76 T（进度 1.8%、剩 1,979 块、约 14 天，落在 1/10 前后）。周内只出 **908 块**，平均 **11.1 分钟**（`timeAvg` 11.16 分钟）。算力只是周 −4.3%、属横盘，所以这不是矿工集体离网，而是「币价跌 → 高成本机队关机或迁移」的滞后读数。[mempool.space](https://mempool.space/api/v1/difficulty-adjustment)

**算力与 hashprice**：blockchain.info 日值 **966 EH/s**（7 日前 1,009 EH/s，−4.3%）。hashprice 12/27 为 **$24.62/PH/日**（周 +13.0%、30 日 −8.5%、同比 −33.9%），12 月均值 $21.97，比 11 月的 $30.08 **−26.9%**。按 $0.065–0.08/kWh 的托管价，盈亏平衡 hashprice 为 S23 Hydro $14.97–18.43、S21j XP Hydro $18.91–23.27、S21 XP $21.27–26.18——今天的价格在 S21 XP 区间内，S23 Hydro 仍有利润。[Simple Mining / Luxor](https://www.simplemining.io/hashprice)

**2026 年度数字**：矿工收入约 **$114.3 亿**（至 12/21）；**14 家上市矿企**在 1/1–11/10 合计卖出 **108,247 BTC**；至少 44 个区块由 solo 矿工挖出，其中一台只有 2.4 TH/s。全年 7 日均算力区间 826–1,051 EH/s，1 月冬季风暴曾让约 200 EH/s 停机。[news.bitcoin.com](https://news.bitcoin.com/mining/bitcoin-mining-2026-year-survival-innovation-transformation/)

**中国 NDRC 的草案（12/22 公示，至 2027-01-21）**：「虚拟货币挖矿活动」扩为矿机的进口、转让、生产、销售、使用、存储、**维修、改装**八类行为，加上矿池的设立/运营/维护与挖矿程序的运行；矿机被定义为「为 PoW 网络设计或配置的、由集成电路 + 供电 + 散热系统组成的服务器」，矿池被定义为「汇集算力、分配计算任务、按算力占比分奖励的网络服务平台」。仍是草案，没有罚则与执行时间表。2021 年那一轮管的是「用电挖矿」，2026 年 2 月央行等八部门管的是「国内销售矿机」，这次连生产、进口、存储、**维修**都写进去了。[Bitcoin Magazine](https://bitcoinmagazine.com/news/china-proposes-wider-crypto-mining)

**矿池（1 周 906 块）**：Foundry USA **25.6%** / AntPool **19.9%** / F2Pool **16.8%**（前三 62.3%）/ SpiderPool 10.0% / ViaBTC 8.3% / Luxor 5.0% / MARA 4.9% / SECPOOL 4.2% / Braiins 2.0% / OCEAN 2.0%。[mempool.space](https://mempool.space/graphs/mining/pools)

## 六、市场与机构：$50K 是流动性事件

**价格路径**：12/20 $47,043（上期收盘 $46,486）→ 12/22 低点 **$44,995** → 12/23 反弹 $48,022（11 月 PCE 超预期后回吐）→ 12/25 两周来首破 5 万，Bitstamp 高点 **$50,667**（$95 亿期权在 Deribit 到期之后）→ 现在 **$50,040**，24h +1.60%、周 **+7.65%**、自低点 +11.2%，市值 **$1.004 万亿**。[CoinGecko](https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true) / [Cointelegraph](https://cointelegraph.com/markets/bitcoin-taps-50k-glassnode-warns-market-bottom-may-not-be-in) / [Bitcoin Magazine](https://bitcoinmagazine.com/markets/bitcoin-price-surrenders-part-of-tuesdays-rally-past-48000-after-hot-november-pce-re)

**Glassnode 的冷水（12/22 周报）**：12/16 曾探 $42.5K 数小时收回，「$41K 附近支撑未必守得住」。历史基数是他最有力的一句：2018 年以来 7 次大跌后，比特币通常待在首个低点上方 12% 内约两个月；15 次崩盘里有 12 次出现向上突破，而其中**一半**在三个月内失败回吐。原文把「第 17 天」标成关键窗口：「若假日期间上 $51K，要看它能不能站住。」[Cointelegraph](https://cointelegraph.com/markets/bitcoin-taps-50k-glassnode-warns-market-bottom-may-not-be-in)

**ETF：周线转正，全年转负**。12/24 单日净流入 **$2.817 亿**（FBTC +$1.408 亿、IBIT +$1.357 亿、BITB +$520 万），抵消 12/21–22 的 $2.939 亿流出后全周 **+$760 万**；12 月至今 **−$17 亿**，11 月 −$62 亿创单月最差（IBIT 约占 85%）。把镜头拉远：2026 年至 12/15 净流出 **−$71.0 亿**（2025 年是 +$213.5 亿），上市以来累计净流入从 2025-10 的 $627 亿降到 $495 亿，净资产从 2025 年底约 $1,150 亿降到 11 月底 **$689.5 亿**；MSBT（4/8 上线）以 +$8.84 亿居 2026 年流入第一。[Cointelegraph](https://cointelegraph.com/news/bitcoin-etfs-281m-christmas-reverse-weekly-losses) / [news.bitcoin.com](https://news.bitcoin.com/bitcoin-etf/bitcoin-etfs-2026-record-outflows-first-losing-year/)

**Strategy：855,000 BTC，但每股含币 −8.7%**。全年净增 182,500 BTC（另卖出 6,948）；4/19 当周花 $25.4 亿买 34,164 BTC，其中 STRC（浮动利率优先股）贡献 86% 的净募资；近期一周回购优先股 **$3.283 亿**，是同期买币金额的近 5 倍。btc-per-share 从 4/20 的 +9.5% 转成 **−8.7%**。[news.bitcoin.com](https://news.bitcoin.com/featured/strategy-hits-855k-btc-after-14-7b-buying-spree-yet-shares-carry-less-bitcoin/)

**宏观与情绪**：11 月 PCE 环比 +0.1%（10 月 +0.3%）、同比 3.8%（前 3.9%），10 年美债 5.04%；恐慌贪婪指数 **16（极度恐慌）**，周内最低是 12/23 的 10。

**政策三条**：

- **国会两委员会 12/23 联名催 PQC**：众院金融服务委（Hill / Waters）与情报委（Crawford / Himes）致「金融服务领袖」信，称后量子迁移是「no-fail mission for both our economy and national security」，把紧迫性归因于「前沿 AI 在网络安全与数学上的进展」。抄送 48 家机构（含 Blockchain Association、CCI、GBBC、Digital Chamber），但**没有截止日期、不点名比特币、不提 NIST 标准**。[Bitcoin Magazine](https://bitcoinmagazine.com/news/house-leaders-urge-financial-institutions)
- **机构口风**：Morgan Stanley 全球数字资产策略师 Felix Stratmann（12/21 播客）说比特币在量子准备上「somewhat behind」——以太坊与 Solana 都指向 2027 年初，比特币慢是因为治理更去中心化；但他强调风险「不否定数字资产命题」，且认为 AI 才是 NSA 警告的核心变量。[Bitcoin Magazine](https://bitcoinmagazine.com/news/morgan-stanley-strategist-says-bitcoin)
- **美国稳定币规则收尾 / 俄罗斯开门**：GENIUS Act 2027-01-18 生效，OCC 12/14 开牌照、12/22 考虑放宽「12 个月费用缓冲」要求，FDIC 定稿规则，财政部 12/24 敲定州级监管规则；CLARITY Act 9 月在参院以 49–50 程序性表决失败，明年 1 月民主党接手国会。俄罗斯这边，Sberbank 12/24 在银行 App 内上线卢布计价的 BTC/ETH 交易，需通过央行 11/26 标准的投资者测试（非合格投资者年限额 30 万卢布），12/1 起已收 4 万余份钱包申请，2027 年初加 USDT 与外部钱包充提。[Cointelegraph](https://cointelegraph.com/magazine/us-crypto-regulation-2026-review-whats-stake-2027) / [Cointelegraph](https://cointelegraph.com/news/treasurys-genius-act-rule-stablecoin-issuers-10b-state-oversight) / [Cointelegraph](https://cointelegraph.com/news/russia-sberbank-bitcoin-trading-live)

## 七、安全与工具：圣诞日的 Coinbase

**攻击发生在 12/25**：Coinbase 确认攻击者利用**存款处理 bug** 提走公司现金，CSO Jeff Lunglhofer 的说法是「a small amount of our corporate cash」，已修补，客户资金与系统未受影响。链上估算有三个版本：MLM Onchain 约 **$8,000 万**，Lookonchain 约 **$8,600 万**；The Block 自己的分析是 **43 个钱包提走 $8,140 万 USDC + $500 万 cbBTC**，资金经 CoW Protocol 换成 ETH 与 DAI 后未再移动。r00k 指出 12/20（$15 万）与 12/23（$40 万）两笔提现可能是预演——脚本反复提走账户余额的 99%，每当有 $38–40 万新入账就再提 99%。规模参照：Coinbase 9 月末现金及等价物 $86 亿，Q3 调整后净利 $7,800 万，**$8,600 万已超其单季经营利润**。[Cointelegraph](https://cointelegraph.com/news/coinbase-christmas-day-exploit-user-funds-safe) / [The Block](https://www.theblock.co/news/business/2026-12-26-coinbase-loses-86-million-more-than-last-quarters-operating-income-to-christmas-day-hack-onchain-data-457852)

**Binance 的 $63 亿案前情（WSJ 12/26）**：WSJ 从朝鲜黑客的数据里恢复出证据——10 月大劫案之前，**另一支**朝鲜黑客组织至少入侵了 5 名 Binance 员工（含 2 名高管），其中一台存有机构托管密钥的电脑被攻陷。攻击者用 Gemini / Claude / ChatGPT / Grok 生成恶意软件与社工脚本，还让模型判断「会不会被安全软件检出」。Binance 称当时已处置、无证据显示机构客户资产受威胁。[news.bitcoin.com](https://news.bitcoin.com/security/wsj-uncovers-undisclosed-binance-breaches-before-6-3b-heist/)

本周比特币协议层与钱包固件没有新漏洞披露；同期的 Lido 验证者运营方 Launchnodes 与 Butter Network 攻击都在以太坊 / DeFi 侧。攻击面连续两周落在交易所的**入账逻辑**与**员工端点**上：Coinbase 是存款记账被脚本化套利，Binance 是员工电脑被 AI 辅助社工拿下——托管密钥的隔离最后总是卡在「人」这一环。

## 八、链上数据速览

- 区块高度 **981,829**；周内 **+908 块**，平均 **11.1 分钟**/块。
- mempool **190,392 笔 / 48.0 MvB**，待确认手续费 0.0837 BTC；费率 **2 / 1 / 1 sat/vB**（最快 / 半小时 / 经济）。
- 难度 **126.67 T**（12/27 05:08 UTC −5.94%），下次预估 **−3.09%** 至约 122.76 T（剩 1,979 块，约 1/10）。
- 算力 **966 EH/s**（blockchain.info 日值，7 日前 1,009 EH/s）。
- 闪电网络 **5,056 节点 / 18,565 通道 / 2,158.67 BTC**（约 $1.08 亿，周 −0.09%）。
- 日交易量：blockchain.info 的 `n-transactions` 端点本周 502/503，**本期缺失**（上周同断）。
- 恐慌贪婪指数 **16（极度恐慌）**。

## 结语

第一，**Hashstone 把整场辩论压成了一道是非题**：新的 `bc1z` 输出类型里能不能留一条只用 secp256k1 的路。196 帖里 22 人支持保留、7 人反对，民意偏保留；但 Waystone 作者的理由——地址复用普遍到改不掉，所以规模化的裸 k1 是**系统性风险**——和保留派的前提其实是同一个事实。如果地址照旧复用，任何「隐藏的量子备份」都只是心理保险。接下来要盯两件事：SHRINCS 的 stateful 索引怎么和 RBF/CPFP 共存（#2407 的评审焦点），以及「opt-in tripwire」会不会被单独立项。

第二，**矿业的主要变量正在从成本变成合规**。hashprice $24.62、难度三连降（−7.18% → −5.94% → 预估 −3.09%）都在压成本线，ASIC 效率仍是矿工唯一能自主选择的变量；但中国把矿机、矿池、维修与改装写进「淘汰类」的监管口径，动的是全球 90% 以上产能的**供给侧**。对一个做硬件的人来说，这条比任何减半模型都值得跟踪：如果八类行为真的执法，先反应在交期与溢价上。

第三，**$50K 是流动性事件，不是需求事件**。Glassnode 的历史基数说突破后三个月失败率 50%，Coinbase Premium 与 STH-SOPR 也只是「接近」而非「确认」。结构上更硬的事实是：过去两年两个最大的边际买家——ETF 与 Strategy——在 2026 年分别变成了净卖方与每股稀释方（−$71 亿、btc/share −8.7%）。一个假日周的 +7.65% 不会改掉这两条。

— Youmoo（㕛木）

*Solid as teak.*
