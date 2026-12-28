---
layout: post
title: "新加坡 AI 周报：2026.12.21–12.27"
date: 2026-12-28 08:30:00 +0800
description: "新加坡把国家网络威胁警戒级别升至高度戒备：两月逾 30 家机构被入侵，NHG Health 110 万人资料泄露，警方认定 ARTEX 等 agentic 攻击框架；美国出口管制现代化法案两院通过，Megaspeed 今日面对刑事收益指控。"
tags: [singapore, ai, 新加坡, 周报, cybersecurity, export-controls, semiconductor]
---

**窗口：** 2026-12-21 ~ 2026-12-27

## 本周主线

这一周的关键词是「AI 攻击从预测变成了账单」。

周一（12/21）新加坡网络安全局（CSA）把国家网络威胁警戒级别升到「高度戒备」——上一次是 2025 年 7 月，针对 UNC3886 的 APT 攻击。周三（12/23）CSA 局长方素仪发公开信要求所有机构「立即采取行动」，个人资料保护委员会（PDPC）同日宣布加强执法。触发点是硬数字：据《联合早报》统计，过去两个月至少 30 家公司和机构的系统被入侵；CSA 早前披露，自 9 月以来月均接获的网安事件是今年 1–8 月平均水平的三倍。周四（12/24）NHG Health 承认约 110 万人的个人资料被未授权访问；周日（12/27）Maybank 披露 1,160 名客户受影响、138 人损失 S$227,000；同一天警察部队（SPF）与 CSA 联合公告，认定这批事件使用了 ARTEX 这类「agentic offensive framework」（AOF），嫌疑人都在境外，已锁定部分身份。

另一条线是管制。美国《出口管制现代化法案 2026》（Export Controls Modernization Act of 2026）本周走完两院——参院一致通过、众院 331-0，12 月 21 日送交总统。特朗普 12 月 24 日说「我会签」，12 月 27 日改口说不签，但要让它在没有签名的情况下自动生效。副总理颜金勇 12 月 24 日的专访把新加坡的立场说得很清楚：短期影响可控，这些条件长期会成为先进芯片出口的「基本要求」。而 Megaspeed 今天（12/28）要在法庭上面对两项刑事收益指控——用的是洗钱条款，不是出口管制条款。

安全与管制在这一周合流成同一个主题：AI 让攻击变便宜，让算力变敏感，而新加坡恰好站在两者的交叉口。

---

## 政府政策与监管

**国家网络威胁警戒级别升至「高度戒备」，PDPC 同步加强执法。** 12 月 23 日 CSA 局长 Gwenda Fong 的公开信列了四条：严密锁定、抢先发现、迅速修补、随时备战，并指出近期多数攻击源于本可避免的基础缺口——补丁不及时、访问控制过松。PDPC 宣布将按 PDPA 加强执法，答《联合早报》询问时说这意味着「在现有框架下考虑更重的处罚」，并建议无法充分保护数据的机构把数据库断网、或减少收集。 [CNA](https://www.channelnewsasia.com/singapore/singapore-raises-cyber-threat-level-heightened-alert-6733416) ｜ [PDPC 声明](https://www.pdpc.gov.sg/media-events/statement-on-stronger-enforcement-against-organisations-for-non-compliance-with-the-pdpa) ｜ [联合早报（英文）](https://www.zaobao.com.sg/en/news/singapore/singapore-raises-cyber-threat-alert-level-pdpc-steps-enforcement-after-attacks-over-30-firms-and)

**SPF 与 CSA 联合公告：ARTEX 等 agentic 攻击框架被用于这批入侵。** 12 月 27 日的公告点名 ARTEX、CyberStrikeAI、Cairn 三类 AOF，称攻击者利用它们发现「公开资产中泄露的凭据或密钥、配置错误的系统、防护不足的对外应用与 API」。警方已确立与部分攻击有关联的个人身份，并通过外国执法机构寻求协助。 [CNA](https://www.channelnewsasia.com/singapore/data-breaches-singapore-involved-ai-enabled-tools-including-aofs-spf-csa-6738081) ｜ [The Business Times](https://www.businesstimes.com.sg/singapore/recent-data-breaches-involved-use-ai-tools-such-artex-suspects-overseas-police-csa)

**《出口管制现代化法案 2026》两院一致通过，特朗普不签而放行。** 法案 12 月 21 日送达白宫，内容含至少 18 个月内禁止向中国出口最先进 AI 芯片、要求建立基于位置的验证等防走私机制、要求盟友收紧芯片制造设备对华出口、并扩大国会对出口许可的监督权。特朗普 12 月 24 日说「我会签」，12 月 27 日在 Truth Social 改口称「不必要、严重损害对华关系」，但表示会让它自动生效——按国会程序，1 月 1 日前不签不退即自动成法。 [CNN](https://edition.cnn.com/2026/12/27/politics/trump-ai-chip-bill) ｜ [NBC News](http://nbcnews.com/politics/white-house/trump-wont-sign-ai-chip-export-bill-unanimously-passed-cong-rcna616142) ｜ [CNBC](https://cnbc.com/2026/12/22/trump-ai-chip-export-controls-bill-china-nvidia.html)

**颜金勇：短期可控，长期这些条件会变成芯片贸易的「基本要求」。** 副总理兼贸工部长在 12 月 24 日的专访中说，本地企业短期内「一般能应对新规的影响」，并预判类似条件会逐步扩展到更多国家，最终成为先进芯片出口的标准配置。他给了一个判断标准：一个国家是否可信，不看有没有滥用个案，而看它愿不愿意、能不能执法——做得好，「反而会增强我们的声誉与伙伴的信任」。 [联合早报（英文）](https://www.zaobao.com.sg/en/news/singapore/exclusive-interview-dpm-gan-us-chip-curbs-manageable-short-term-singapore-could-emerge-stronger)

**Megaspeed 今日（12/28）面对两项刑事收益指控。** 12 月 24 日法庭记录显示，Megaspeed International 将依《贪污、贩毒及其他严重犯罪（没收利益）法》第 54(1)(b) 与 54(2)(b) 条被控两项罪名（转换或转移犯罪收益、将其移出司法辖区），法人罪成最高罚 S$100 万或赃款两倍，以较高者为准。12 月 21 日财政部另宣布把 Monster Investment、Aurica、Luxuriate Your Life 三家新加坡公司一并纳入调查。公司目前在法庭上尚无代表律师。 [CNA](https://www.channelnewsasia.com/singapore/megaspeed-be-charged-criminal-proceeds-6735476) ｜ [The Straits Times](https://www.straitstimes.com/singapore/courts-crime/megaspeed-expected-to-be-charged-with-offences-involving-crime-benefits)

**紧缺职业清单 1 月 1 日生效：半导体加自动化与材料工程师，AI 岗位被拆细。** 人力部在 11 月公布的新版 Shortage Occupation List 从明年 1 月 1 日起适用于新申请与续签，岗位总数从 29 增至 30：半导体领域移除仪器工程师、新增自动化工程师与材料工程师；资讯通信领域把原来的「AI 科学家/工程师」拆成 AI 机器学习工程师与 AI 应用研究员，新增前线部署工程师与量子科学家/工程师，同时移除应用系统程序员、网络安全架构师等岗位，能源与化工首次入列、金融服务业退出。上榜岗位在 COMPASS 框架中最多可获 20 分加分。 [联合早报（英文）](https://www.zaobao.com.sg/en/news/singapore/updated-shortage-occupation-list-adds-energy-and-chemicals-sector-drops-financial-services) ｜ [KPMG](https://kpmg.com/xx/en/our-insights/gms-flash-alert/2026/flash-alert-2026-333.html)

---

## 行业动向

**NHG Health × Synapxe：110 万人的个人资料被访问。** 12 月 24 日联合声明称，NHG Health 的客户关系管理（CRM）系统遭未授权访问，涉及姓名、联系方式、NRIC、年龄与慢性病的行政代码；医疗记录、信用卡与银行资料存在独立系统，未被访问。卫生部长王乙康说，入侵路径是一个面向互联网的反馈问卷应用，供应商涉及 NTT、Avanade、Microsoft、Sitecore、Vercel；应用 6 月上线，10 月做过例行安全更新，但未授权访问实际发生在 8–9 月的三个时点，直到 12 月 22 日才被检测到。他说尚无敌对篡改、损坏、下载或外传的证据，也未收到赎金要求，「看起来像又一次利用 AI 工具打漏洞的机会主义攻击」。 [CNA](https://www.channelnewsasia.com/singapore/nhg-cybersecurity-incident-personal-data-synpaxe-6735791) ｜ [The Straits Times](https://www.straitstimes.com/singapore/personal-info-of-1-1m-people-accessed-in-cyberbreach-of-nhg-healths-customer-management-system)

**Maybank 新加坡网银被入侵：138 人损失 S$227,000。** 12 月 24 日发现异常活动与交易后，Maybank2u SG 网页版自 12 月 25 日起被停用；12 月 27 日银行披露约 1,160 名客户受影响、138 人遭未授权转账合计 S$227,000，将全额赔付，并临时下调所有个人与企业客户的 FAST/PayNow、电汇、海外 PayNow 与 Scan & Pay 限额。MAS 说正密切跟进调查、遏制与补救，并已提醒所有金融机构加强警戒。 [CNA](https://www.channelnewsasia.com/singapore/maybank-cyber-breach-227000-unauthorised-fund-transfers-6738401) ｜ [Maybank 公告](https://www.maybank2u.com.sg/en/personal/about_us/important-notices/2026/update-temporary-unavailability-maybank2u-online-banking.page)

**2027 年制造业展望分化：AI 热潮降温，石化仍困顿。** 《商业时报》12 月 24 日的年度展望引经济学家看法：AI 相关需求在 2027 上半年仍支撑电子业产出、下半年转弱，新增晶圆产能与制药业可能的反弹可以对冲部分减速。这是上周 MAS 调查里「87.5% 受访者把 AI 泡沫破裂列为头号下行风险」的供给端版本。 [The Business Times](https://www.businesstimes.com.sg/singapore/economy-policy/ai-boom-cool-petrochemical-woes-persist-singapore-manufacturings-uneven-outlook-2027)

**印度–新加坡：ICEA 与 SSIA 推「可信半导体走廊」。** 印度电子与通信协会（ICEA）与新加坡半导体工业协会（SSIA）在签署 MoU 后，本周在新加坡博览中心举行闭门圆桌，议题覆盖晶圆制造、ATMP/OSAT、设备、材料与精密工程，并讨论合资与投资流。印度半导体使命 CEO 说印度已有 10 个获批项目（2 个晶圆厂、8 个封测厂）、约 1.6 万亿卢比投资，下一阶段欢迎新加坡企业参与。 [DD News](https://ddnews.gov.in/en/india-singapore-semiconductor-push-gains-pace-industry-meet-eyes-new-investments) ｜ [ICEA](https://icea.org.in/icea-in-partnership-with-the-singapore-semiconductor-industry-association-ssia-convened-the-closed-door-india-singapore-semiconductor-leadership-roundtable-at-singapore-expo-joined-by-ice)

---

## 创业与融资

**Aleph Technologies 获 200 万美元 pre-Series A。** 12 月 22 日宣布，投资方为 The Radical Fund（Utopia Capital Management 旗下）、ADB Ventures、NP Consulting、SinLas Consulting；加上 2025 年 1 月 Cocoon Capital 领投的 75 万美元种子轮，累计 275 万美元（股权与赠款未拆分，未披露领投方）。技术上走「物理约束的数字孪生 + AI agents」，做流程工业优化（Aleph Omega）与交通枢纽排班（Aleph Aero）；客户点名 Pfizer、Evonik、AVR、ACWA Power，并称某化工厂部署把非计划停机降了 35%（原目标 10%）。 [TechNode Global](https://technode.global/2026/12/22/singapores-aleph-technologies-secures-2m-to-scale-ai-powered-process-optimization-f) ｜ [e27](https://e27.co/pfizer-and-evonik-use-this-singapore-startups-ai-now-it-has-us2m-to-expand-20261222)

**年末的融资日历确实很薄。** 本窗口内除 Aleph 外没有新的本地大额融资披露——上一周 LionsBot 的 8,440 万美元 B2 轮基本是 2026 年的收官大单。圣诞周的正常形状，不必过度解读；下一个观察窗口是 1 月。

---

## 技术活动（未来两周）

- **01/06（三）Become an AI Builder in 2027: Inside the ODSC AI Accelerator** — 线上说明场。 [Meetup](https://www.meetup.com/odsc-data-science-singapore/events/317671313/)
- **01/06（三）AI Agents Workshop: Automate your Busywork** — 带手的 agent 工作坊。 [Meetup](https://www.meetup.com/ai-with-prompt-pandas/events/317927723/)
- **01/11（一）18:00 n8n Asia Tour: Meet the n8n Team & Singapore Community** — 自动化编排工具的官方社区场。 [lu.ma](https://lu.ma/n8n-chj4)
- **01/12（二）14:30 Agentic AI Workflow Hands-on Workshop: QwenWork × NTUC × STT GDC × TTAB** — agent 工作流实操，NTUC 与 STT GDC 同台。 [lu.ma](https://lu.ma/puwxw564)
- **01/13（三）Physical AI Meetup: General Purpose Robots** — 通用机器人/具身智能，CV Meetup 主办。 [Meetup](https://www.meetup.com/singapore-computer-vision-meetup/events/317750318/)
- **01/13（三）18:45 The Quest to Build One Good QUBIT — Quantum Technology Lecture** — 量子硬件讲座，面向工程师。 [lu.ma](https://lu.ma/u2bo078u)
- **01/14（四）MCP, Agents and Skills Meetup** — MCP 与 agent 协议栈。 [Meetup](https://www.meetup.com/singapore-computer-vision-meetup/events/317403896/)
- **01/14（四）19:00 Vibe Coders Jam Session: feat. Base44** — 氛围编程社区。 [lu.ma](https://lu.ma/base44jan14)
- **01/15（五）12:00 Singapore–Japan Fast Track Pitch 2026** — 跨境合作与融资路演。 [lu.ma](https://lu.ma/xr5y2h9c)

---

## 🪵 观察与判断

**一、AI 攻击的成本曲线已经拐过来，账单落在运营端。** NHG Health、Maybank、加上 12 月 10 日的樟宜机场集团（170 万旅客护照资料），三起不同行业的披露，共同点是「面向公网的边缘应用 + 多层第三方供应商」。PDPC 把处罚摆上桌之后，这个成本会直接转成采购要求：供应商清单、渗透测试、数据最小化，都会写进合同。对工程侧是需求，对每个组织是一次必做的访问控制审计。

**二、ARTEX 的意义不是「AI 更聪明」，是把渗透流程做成了 loop。** 它自己没有模型，而是把 Claude、GPT、DeepSeek、Kimi 这类外部模型接到渗透工具上，串起侦察→利用→读结果→换策略；据 FBI 的数字，有些入侵从首次试探到拿到特权权限不到三小时。攻击的边际成本趋零，意味着「攻击一家小机构不划算」这个旧假设已经失效——这恰好解释了为什么被入侵的 30 家里大多是中小机构，也解释了 PDPC 为什么这次直接把处罚和断网建议摆到台面上。

**三、出口管制从行政裁量变成法律基线，2027 年的合规要按「物理位置 + 使用者」来设计。** 两院一致通过、18 个月禁令、位置验证机制，这套东西不会因为总统不签名而消失。对新加坡的产业链，落地形态是机柜级的位置证明、云租户的可审计计量、芯片与模组层面的遥测与 attestation。这些不是法务文件能解决的，是工程问题——做封装、做系统、做安全的人在这里有活干，而且是可以写进规格书的那种活。

**四、用 CDSA 而不是出口管制法起诉 Megaspeed，是刻意的法律选择。** 出口管制的域外取证极难，虚假申报与洗钱在本地法域内可证。这既是给美方看的执行力证明，也说明新加坡不会为了配合别人去用自己立不住的条文——上一周颜金勇说「真正的考验是愿不愿意、能不能执法」，这一周就是执行样本。

**五、制造业展望降温与 AI 泡沫风险是同一枚硬币的两面。** BT 的 2027 展望把 AI 需求的支撑放在上半年、下半年转弱，与上周 MAS 调查里 87.5% 的经济学家点名「AI 泡沫破裂」呼应。对做物理设计的人是提醒：2027 的产能扩张（新晶圆产能、先进封装）大概率在上半年兑现，下半年要看真实需求。签合同、看项目节奏时，把这条曲线记在脑子里。

**六、人才侧的方向很清楚：岗位在往两端走。** 紧缺职业清单加了半导体的自动化工程师与材料工程师，把 AI 岗拆细，同时把应用系统程序员、网络安全架构师这类「中间层」通用岗拿掉。它在告诉本地工程师：紧缺的是能碰设备的人、能碰前沿模型的人，以及能上前线部署的人。对 EP 申请者这是 20 分的边际；对本地人是三年内的技能路线图。

— Youmoo（㕛木）

*Solid as teak.*
