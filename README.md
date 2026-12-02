# 方果订单规则｜fangguo-order-rules

## FANG-333 订单选物流规则

2026-12-02 发布研发评审稿 **v2.19**。已有工厂的国内单改厂时预览新厂兜底；Excel 新增分别说明普通快递和共享结果；商家 Shopify／Amazon 与 Temu 头程按各自入口解释首次预选。研发从[旧入口的写入与原运单保护](FANG-333-订单选物流规则/订单选物流规则-PRD.md#legacy-writer-protection)核对切换范围，测试从[现行代码依据](现状梳理.md#code-review-885)对照预期。

- [系统现状](现状梳理.md#logistics-current-entries)按商家、工厂的旧入口查谁维护配置、订单在哪一步读取。
- [订单选物流规则 PRD · 目标设计](FANG-333-订单选物流规则/订单选物流规则-PRD.md#target-design)从商家设偏好、工厂用资源写到订单上的结果解释。
- [同一份 PRD · 存量迁移与切换](FANG-333-订单选物流规则/订单选物流规则-PRD.md#migration-cutover)按旧入口核对配置去向、在途订单和切换验收。
- [在线预览订单选物流原型](https://xuqiang97.github.io/fangguo-order-logistics-rules-prototype/)（v2.19，免登录） · [公开提交 93ea74a](https://github.com/xuqiang97/fangguo-order-logistics-rules-prototype/commit/93ea74a66a91e6feec9817b39fbf0cdbe8899520)
- [v2.19 原型 HTML 源文件](FANG-333-订单选物流规则/订单选物流规则-原型.html) · 商家「我的订单」可演练换厂。「原型说明 → 旧入口回归样例」可演练 Excel 导入与商家渠道首次预选。
- 11 月 30 日研发评审可从[八项旧行为的代码依据](现状梳理.md#review-evidence-20261130)进入，再按[旧入口定位对应验收步骤](FANG-333-订单选物流规则/订单选物流规则-PRD.md#review-by-entry)。
- v2.15 核查依据 · [Temu 首次预选的单模式范围与蓝马切页旧勾选](现状梳理.md#temu-tail-first-preview-mode-20261126)
- v2.13 核查依据 · [国内子单部分有号时改快递与仅预约](现状梳理.md#domestic-partial-waybill-20261126) · [网点双入口、候选组多仓及 PPY 父单结果](现状梳理.md#resource-tail-review-20261126) · [蓝马与 ERP 网页上传 Temu 原运单及回执](现状梳理.md#lanma-waybill-upload-20261126)
- v2.12 核查依据 · [指定邮编的多店铺仓与双字段差异](现状梳理.md#tail-postal-warehouse-20261126) · [国内单首次设厂的快递取值](现状梳理.md#domestic-first-factory-20261126) · [蓝马尾程接入身份与提交服务](现状梳理.md#lanma-tail-config-20261126)
- v2.11 代码核查依据 · [国内兜底候选](现状梳理.md#domestic-fallback-dx-20261126) · [Temu 换厂面单归属](现状梳理.md#temu-y2-first-label-owner-20261126) · [TikTok 原包交寄](现状梳理.md#tiktok-us-handover-20261126)
- [迁移核查记录](现状梳理.md#logistics-code-evidence-20261126)

## 2026-11-11 项目初始化记录

方果订单规则相关产品工作的独立项目。**当前聚焦履约规则中心的概要方案，以及物流匹配、预约下单、标记发货相关规则梳理。** 持续维护现状、方案与必要的设计材料，范围随真实任务确认。

内容截至 **2026-11-11**。当前是项目初始化与方案准备阶段，尚未完成现状实操核验或形成经评审的概要方案。

## 从这里继续

| 文件 | 用途 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | 协作规则、事实边界、负责范围与发布约定 |
| [现状梳理.md](现状梳理.md) | 保存摘要已知线索，逐步补充真实规则、页面与业务案例 |
| [方案.md](方案.md) | 维护一份当前方案，从概要逐步细化，承载本次评审准备 |

下一轮先阅读以上文件，围绕现有物流规则和真实案例推进；需要素材、原型或详细设计时再按实际内容增加文件。

## 会议背景与近期目标

2026-11-11 17:43 的履约规则中心讨论提出：参考领星、赛狐的设计思路，采用“条件通用、动作特定”的框架，整合分散的规则，考虑商家端与工厂端的同步和执行。项目近期优先拆合单、物流预约下单及标记发货；赠品沿用既有智能解码方向，选仓低优先级。以上为**会议摘要中的方向**，竞品和系统行为尚未独立验证。[框架 S003][s003] · [功能优先级 S012][s012]

近期产出是概要方案与现有订单物流规则清单，摘要安排徐强与发言人4共同准备，后者在摘要中称佳钰。**评审时间为2026-11-13（周五）15:00，Asia/Shanghai，已由徐强本人确认。** 摘要要求周五前准备；“11月内审、12月上线”仍是项目计划，具体范围及上线日未明确。[安排 S012][s012] · [计划 S011][s011] · [人工确认 S013][s013]

<a id="scope"></a>
## 徐强的负责范围与协作边界

| 范围 | 当前承接方式 | 依据 |
| --- | --- | --- |
| 概要方案与现有规则梳理 | 与发言人4共同准备，结合订单物流策略梳理条件、动作及双边同步问题 | 会议摘要 [S012][s012] |
| 物流匹配、预约下单、标记发货 | 本项目当前重点；围绕本人平台/物流经验推进相关产品分析和设计 | 会议摘要 [S007][s007]、[S008][s008]、[S010][s010]及本次建项约定 |
| 拆单 | **不由徐强负责**；需要时记录与物流的交接，相关边界留待后续确认 | 徐强2026-11-11人工更正 [S013][s013] |
| 合单及实际研发分工 | 未进一步明确，不因“拆合单”合称或“设计与实现”字样扩大本人职责 | 摘要 [S010][s010]与人工更正的适用范围 [S013][s013] |
| 整体框架把控 | 摘要记载由发言人1负责，身份未确认；徐强参与概要方案不等于被指定为全部模块负责人 | 会议摘要 [S010][s010] |

## 推进方式

1. **看清现状**：从已有物流配置、实际订单案例与同事说明中确认触发时机、条件、动作和结果，写入[现状梳理](现状梳理.md)。
2. **圈定范围**：区分本次需要统一的已有逻辑与拟新增能力，明确本人负责内容及上下游交接。
3. **形成框架**：以已知规则为依据讨论共用条件、特定动作、执行时机及双边协作，不预设全部设计结论。
4. **用案例核对**：取得真实案例后走查匹配、下单、承运商识别和标记发货的衔接，补充概要方案及待评审事项。

这是2026-11-11用户同意采用的项目推进方法，不把项目初始化写成已经完成业务梳理、设计或验收。

<a id="sources"></a>
## 来源与其他仓库的分工

本次初始化只引用会议库的 **M-20261111-02** 及本人补充，基准提交为 `ee412e14b6f216d6d85b8e902ec89aa56ac40523`。

- [会议纪要（固定版本）][minutes]、[原始摘要与人工补充（固定版本）][source]：可追溯的建项背景。未核对完整转写、录音或实际系统。
- [本人概要方案行动（当前）][action]、[团队内审与上线计划（当前）][team-action]：持续状态在会议库的 `tracking/` 维护；本项目不复制一套任务台账。
- [当前待确认问题][questions]：已有疑问保留原ID；本项目的设计分析回链相关问题，不另建同义状态清单。
- `fangguo_meeting_minutes` 保存会议与跨会议跟进；本项目保存具体产品方案；`fangguo-erp-research` 保存通用系统/行业研究，本次未读取或复制其资料。

跨仓库来源使用完整 GitHub 链接，固定版本用于证据、`main`用于当前状态。另一台电脑无需存在相同的本地目录；遇到后续变更，应注明新证据日期和版本，不静默改写当时背景。

## 本地使用与保存

本项目使用 Markdown 和 Git，无需安装依赖。原始截图、导出附件、录音及临时工作文件默认放在忽略的 `.local/`，有实际材料时再创建；需要进入正文的证据先脱敏并记录环境、日期及范围。

2026-11-11用户已授权初始化本项目并发布 GitHub **私有仓库**。后续普通讨论和修改默认保存在本地，提交推送按用户当次授权执行。仓库保持私有；不启用 Pages、不向参会者发送内容、不把本项目当作业务系统代码仓库。

继续讨论可直接从这句话开始：

> 请先读 README.md、AGENTS.md、现状梳理.md 和方案.md，接着梳理履约规则中心。重点是物流匹配、预约下单和标记发货，拆单不由我负责。先结合现有页面和真实案例理解当前规则，再逐步形成概要方案。

[minutes]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/README.md
[source]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/source.md
[s003]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/source.md#s003
[s007]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/source.md#s007
[s008]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/source.md#s008
[s010]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/source.md#s010
[s011]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/source.md#s011
[s012]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/source.md#s012
[s013]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/ee412e14b6f216d6d85b8e902ec89aa56ac40523/meetings/2026/2026-11-11_02_履约规则中心/source.md#s013
[action]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/main/tracking/actions.md#m-20261111-02-a01
[team-action]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/main/tracking/actions.md#m-20261111-02-a02
[questions]: https://github.com/xuqiang97/fangguo_meeting_minutes/blob/main/tracking/questions.md#current-focus
